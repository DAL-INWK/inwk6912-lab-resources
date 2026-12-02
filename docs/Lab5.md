# Lab 5 - Network Monitoring with gNMI Telemetry

This lab replaces SNMP polling in Lab 4 with streaming telemetry. The tools used in this lab are gnmic (a gNMI collector), Prometheus (a time series database with alerting), and Grafana (dashboards). Ansible deploys the collection stack from a single file.

Three questions run through the lab. What should be collected, and why? How often, and what does the choice of interval hide from the operator? What should raise an alert, and how soon?

# Lab Objectives

By the end of this lab, you will be able to:

1. Derive a telemetry collection plan from monitoring requirements, and justify each metric, interval, and subscription mode.
2. Estimate the storage and network cost of a collection plan before building it.
3. Discover the telemetry paths a device supports using gNMI, and subscribe to them with gnmic.
4. Deploy a collection stack with Ansible, and build a dashboard and alert rules that serve the requirements.

# Lab Environment and Preparation

You will need:

- Your assigned Ubuntu VM IP address provided in Brightspace: ________________.
- netlab, Containerlab, Docker, Docker Compose, and Ansible preinstalled.
- The Arista cEOS Docker image available locally.
- The telemetry kit provided by your instructor in the classroom repository, at `~/labs/reference/lab5/telemetry`.
- Your classroom git repository.



## If Things Go Wrong

>- If netlab up reports that a node failed to start, run netlab down before trying again.
>- If Observium from Lab 4 is still running, stop it before starting this stack. If a container in the stack does not start, check its log with `docker compose logs <service>` in the telemetry folder.
>- If gnmic reports connection refused, gNMI is not enabled on the device yet. Run the Ansible play with the tag `gnmi` first.
>- If Prometheus shows no data, check the Targets page. The gnmic target must be up.
>- Metric names depend on the paths you subscribe to. If a query returns nothing, look at the real names in the gnmic endpoint before changing anything else.
>- If you forget to restore a link that you failed, the next experiment starts from the wrong state. Restore after every experiment.
>- If you damage the VM itself rather than just the lab environment, stop and contact your instructor.


# Part A: Designing the Monitoring

## Task 0: Deploy the Fabric and Review the Kit

Objective: bring the topology up and familiarize yourself with the management kit.

This lab uses the fabric from Labs 2 and 3.

1. Create the lab's folder structure and copy the topology from lab 3 (or lab 2) (note: lab2 topology includes Jinja2 templates).

   ```bash
   mkdir -p ~/labs/lab5/topology
   cp ~/labs/lab3/topology/dc-fabric.yml ~/labs/lab5/topology/
   ```

2. Clone the lab kit.

   ```bash
   git clone -b lab5-kit --single-branch \
       https://github.com/DAL-INWK/inwk6912-lab-resources.git \
       ~/labs/lab5/telemetry
   ```

3. Deploy the fabric.

   ```bash
   cd ~/labs/lab5/topology
   netlab up dc-fabric.yml
   ```

4. Confirm that all BGP sessions are established.

   ```bash
   ansible r11 -m arista.eos.eos_command -a "commands='show ip bgp summary'"
   ```

5. Look at the files in the telemetry kit. Read `telemetry_vars.yml` and the three templates. Identify where each design decision you will make in this lab is stored.

   ```bash
   cd ~/labs/lab5/telemetry
   tree
   cat telemetry_vars.yml
   ```

   Note: you could replace `tree` with `ls -R`

6. Note the name of your topology in the `name` field of `dc-fabric.yml`. It must match `lab_name` in `telemetry_vars.yml`, because the device addresses are the container names that Containerlab creates.

### Questions and Deliverables

1. Provide the output of `show ip bgp summary` from r11.
2. From `telemetry_vars.yml`, answer the following: which paths are collected, how often they are collected, how often Prometheus reads them, and when an alert fires.

## Task 1: Designing the Collection Plan

Objective: decide what to collect, and why.

Telemetry consume resources. Every collected metric needs storage and network bandwidth on the management path. A collection plan must include only what serves a purpose for the operator.

The monitoring requirements for this fabric are M1 to M5 in Appendix A. They are in addition to the design and reliability requirements of the earlier labs.

1. Read M1 to M5. For each one, decide which measurements are needed to satisfy it. Also decide whether it is best served by a sampled counter or by an event.

2. In your lab report, create a table using the structure below. The first row is completed as an example. Plan at least four rows. Consider interface traffic, errors and discards, interface state, and BGP.

   | Metric | Req. | gNMI path | Mode | Interval | Why this interval |
   | :------ | :--- | :------- | :--- | :--- | :-------- |
   | Inbound octets per interface | M1 | /interfaces/interface[name=*]/state/counters/in-octets | sample | 10 s | M1 needs a view every 30 s or better, and a counter sampled every 10 s gives three samples inside that window |

3. Estimate the cost of your plan with the formulas below. The fabric has 12 fabric interfaces (every link has two ends). Count only these. Assume 2 bytes of storage per sample after compression and 150 bytes per gNMI update on the wire.

   ```text
   series              = interfaces x metrics per interface
   samples per day     = 86,400 / interval in seconds
   storage per day     = series x samples per day x 2 bytes
   telemetry traffic   = series / interval in seconds x 150 bytes x 8 bits (bit/s)
   ```

4. Check your totals against M4 (storage) and M5 (telemetry traffic).

5. Repeat the calculation for a larger fabric: 100 leaves with 56 interfaces each, the same metrics per interface, at an interval of 1 second. Compute the storage per day.

### Questions and Deliverables

1. Complete the table in step 2 including the cost calculation.
2. Which requirement is the most expensive to satisfy in your plan, and which interval choice drives the cost?
3. In the small fabric, the cost limits are nowhere near binding. In the large fabric, they are. What does that tell you about when interval and cardinality matter in a design?
4. For each metric in your plan, state whether an operator can act on it directly. A metric nobody looks at is a cost with no benefit. Remove one metric from your plan and justify the removal.

## Task 2: Discovering Telemetry Paths

Objective: find out which of the paths in your plan the device actually supports, and what the data looks like.

The OpenConfig paths in your plan are what you want. What the device supports is what you get. You discover the difference with gNMI itself.

Note: Use Appendix B for guidance.

1. Enable gNMI on all devices, using only the tagged play of the Ansible playbook. This does not start the collection stack.

   ```bash
   cd ~/labs/lab5/topology
   ansible-playbook ../telemetry/deploy_telemetry.yml --tags gnmi
   ```

2. Ask one device for its capabilities. The gnmic container image is used as a command line client. Replace the lab name if yours differs.

   ```bash
   docker run --rm --network host ghcr.io/openconfig/gnmic:latest \
     -a clab-dc-fabric-2-r21:6030 -u admin -p admin --insecure capabilities
   ```

3. Read the state of one interface to see which leaves exist under the counters.

   ```bash
   docker run --rm --network host ghcr.io/openconfig/gnmic:latest \
     -a clab-dc-fabric-2-r21:6030 -u admin -p admin --insecure \
     get --path "/interfaces/interface[name=Ethernet1]/state"
   ```

4. Repeat the above command for the BGP neighbor state and for the interface counters you plan to collect. Replace the path with this BGP path.

   ```text
   /network-instances/network-instance[name=default]/protocols/protocol[identifier=BGP][name=BGP]/bgp/neighbors/neighbor/state
   ```

5. Run a short subscription and watch the updates arrive. Stop it with Ctrl-C after a few updates.

   ```bash
   docker run --rm --network host ghcr.io/openconfig/gnmic:latest \
     -a clab-dc-fabric-2-r21:6030 -u admin -p admin --insecure subscribe \
     --path "/interfaces/interface[name=Ethernet1]/state/oper-status" \
     --mode stream --stream-mode on-change
   ```

6. Correct your collection plan. Mark every row as supported or not supported on this device, and replace the unsupported ones with the closest alternative you found.

### Questions and Deliverables

1. Provide the list of YANG models returned by the capabilities request (a short excerpt is enough) and say which of them you will use.
2. Provide the output of one `get` request and identify the counter leaves available under it.
3. Which paths in your original plan were not supported or returned different data than you expected? What did you do about it?
4. In step 5, how many updates arrived before you stopped the subscription, and what triggered each one?


# Part B: Building and Testing the Monitoring

## Task 3: Deploying the Stack with Ansible

Objective: turn your collection plan into a running collection system, and check that the data arrives.

You do not edit the configuration of gnmic, Prometheus, or the alert rules by hand. They are generated by Ansible from `telemetry_vars.yml`. This keeps the design decisions in one reviewed file, and it means that the stack is rebuilt the same way each time.

1. Edit `telemetry_vars.yml` so that its `subscriptions` list matches your corrected collection plan. The file already contains two subscriptions: interface counters sampled every 10 seconds, and interface state sent on change. Add the subscriptions you need for the other rows of your plan, for example BGP neighbor state and counters.

2. Deploy the stack.

   ```bash
   ansible-playbook ../telemetry/deploy_telemetry.yml
   ```

3. Check that the three containers are running and that gnmic is subscribed to all five devices.

   ```bash
   cd ~/labs/lab5/telemetry
   docker compose ps
   docker compose logs gnmic | tail -n 20
   ```

4. Look at the metrics that gnmic exposes. Find the real names of your metrics, and the labels they carry.

   ```bash
   curl -s localhost:9804/metrics | grep -v "^#" | head -n 20
   curl -s localhost:9804/metrics | grep -i oper_status | head
   ```

5. In a browser, open Prometheus at `<your VM IP address>:9090`. On the "Status -> Target Health" page, confirm that the gnmic Endpoint is up. In the "Query -> Graph" page, run a query for one of your metrics: "gnmic_interfaces_interface_state_counters_out_pkts".

6. Generate some traffic so that the counters change. Open a session on r21 and send a stream to the loopback of r23.

   ```text
   netlab exec r21 ping <r23-loopback> source <r21-loopback> \
   size 1400 interval 0.01 repeat 100000
   ```

### Questions and Deliverables

1. Provide a list of the subscriptions you chose in Step 1.
2. Provide the list of metric names and labels you found in step 4, and explain how the names are built from the subscription name and the path.
3. Why is Prometheus configured to read the gnmic endpoint every 10 seconds, and what happens if it reads less often than the sample interval of a subscription?
4. The alert templates match metric names with a regular expression instead of an exact name. State one advantage and one risk of that choice.

## Task 4: Building a Dashboard

Objective: decide what an operator needs to see at a glance, and build it.

Requirement M1 says what the operator must see the traffic rate on every fabric interface, with a resolution of at most 30 seconds. What else an on-call engineer would need in the first minute of an incident?

1. In a browser, open Grafana at `<your VM IP address>:3000`. The Prometheus data source is already configured. Use username/password="admin/admin". When prompted, change the password to "Meilab123"

2. Create a dashboard with a variable named `node`. Its values come from a query on the data source. Variables allow you to create a dynamic dropdown at the top of your dashboard so you can switch between routers (e.g., `r21`, `r22`, `r23`).

   a. Click the Gear icon (Dashboard options) in the right header of the Grafana UI.

   b. Navigate to Variables, then click on "+" sign (Add new variable).

   c. Click on Query and enter these settings:

      - Name: `node` *(all lowercase)*
      - Label: `Node` *(optional)*
      - Description: `Router`
      - Refresh: `On Dashboard Load` (or `On Time Range Change`)
      - Query Options: Click "Open variable editor" select Prometheus data source if not selected, then select "Classic query" type and the following PromQL query:

      ```text
      label_values({__name__=~"gnmic_.*oper_status"}, source)
      ```


   d. Scroll down and click Apply. You should see a dropdown menu of router names in the upper left side of the dashboard.
   
   e. Click the Save button at the top right of the dashboard header to save your changes. Change the Title of dashboard to "Lab 5" before clicking Save.

4. Add a panel for Inbound Traffic to the dashboard.

   a. Click on Edit on the upper-hand side of the dashboard. Click on the "+" sign to add an element then add a Panel

   b. Click Configure visualization.

   c. Make sure Prometheus data source is selected.

   d. Click on the Code button and and enter:

      ```promql
      rate({__name__=~"gnmic_.*counters_in_octets", source="$node"}[30s]) * 8
      ```
   e. Click "Run queries". You should see a graph displayed.

   f. Panel Configuration / Styling:

      - Title: Inbound Traffic (bps)
      - Unit: Go to panel settings on the right sidebar $\rightarrow$ Standard options $\rightarrow$ Unit $\rightarrow$ select data rate $\rightarrow$ bits/sec (SI) so Grafana scales kilo/mega/gigabits automatically.


6. Add a panel for Outbound Traffic.

   a. Duplicate the existing panel. Move the cursor to the upper-right corner of the panel, click on menu and select Duplicate.

   b. Change the title to Outbound Traffic (bps)

   c. Click on Edit Visualization and change the query to:

   ```promql
   rate({__name__=~"gnmic_.*counters_out_octets", source="$node"}[30s]) * 8
   ```

   d. Click Back to go back to the dashboard


8. Add a third panel for Interface State. This panel displays interface operational up/down status across all nodes simultaneously.

   a. Add a panel using similar steps to the above.

   b. Enter the following query:

      ```promql
      {__name__=~"gnmic_.*oper_status", source="$node"}
      ```
   
   c. Change Visualization Type: In the right sidebar All visualizations picker (near the top right), change the panel type from *Time series* to *State timeline*.

   d. Configure Value Mappings:

      - Title: Interface Operational State
      - Scroll down the right sidebar to Value mappings. Add two explicit mappings so numerical values map to readable text:
      - Value `1` $\rightarrow$ Text: `Up` (Color: Green)
      - Value `0` $\rightarrow$ Text: `Down` (Color: Red)
      - Remove the threshold.

   e. Click Back to go back to the dashboard.

10. Look at your dashboard while the traffic stream from Task 3 runs. Find the traffic from r21 to r23 on the interfaces of r21 and on the spine that carries it.

### Questions and Deliverables

1. Provide a screenshot of the dashboard with the traffic stream visible.
2. Explain the purpose of each panel in one sentence and name the requirement it serves.
3. The inbound traffic of the spine interface is slightly different from the outbound traffic of the leaf interface at the other end of the same link. Explain two reasons.
4. Dashboards are for people who are already looking. State one failure that your dashboard would not reveal unless someone happened to be watching.


# Wrap Up

Stop the stack and the fabric. The data is not needed after the lab.

```bash
cd ~/labs/lab5/telemetry
docker compose down -v
cd ~/labs/lab5/topology
netlab down
```

Commit your work.

```bash
cd ~/labs
git add lab5
git commit -m "Add Lab 5 telemetry design"
git tag lab5-complete
```

# Submission


Provide the answers to the questions in each task in .docx or .pdf format. Do not append the answers to this assignment file.


# Appendix A: Monitoring Requirements

These requirements apply to the fabric of Labs 2 and 3. Requirement IDs continue the series used in the earlier labs.


: Monitoring Requirements

| ID | Requirement |
|---|--------|
| M1 | An operator can see the traffic rate on every fabric interface, with a resolution of 30 seconds or better. |
| M2 | A link failure is alerted within 15 seconds of the failure. |
| M3 | A BGP session flap or a link flap is recorded and alerted, even if it lasts only a few seconds. |
| M4 | Telemetry data is retained for 14 days and fits in 2 GB of storage. |
| M5 | Telemetry traffic uses no more than 1 percent of the capacity of the management path, taken as 1 Gbit/s. |


# Appendix B: Reading the capabilities output

The capabilities response answers *which models the device implements*, not *which paths carry data*. Use it as a filter first, then confirm each chosen path with `get` and `subscribe`.

1. Find your models. Search the list rather than reading it. `grep` narrows it quickly:

   ```bash
   docker run --rm --network host ghcr.io/openconfig/gnmic:latest \
     -a clab-dc-fabric-2-r21:6030 -u admin -p admin --insecure capabilities \
     | grep -E 'interfaces|if-ethernet|network-instance|bgp'
   ```

2. Map plan rows to models, not to whole paths. The models you need for the four example rows are almost all in the list:

   | Plan row | Model(s) to look for | Starting path |
   |---|---|---------|
   | Interface traffic | `openconfig- interfaces`, `openconfig- if-ethernet` | `/interfaces/interface[name=*]/state/counters` |
   | Errors and discards | same as above | `/interfaces/interface[name=*]/state/counters/in-errors` etc. |
   | Interface state | `openconfig- interfaces` | `/interfaces/interface[name=*]/state/oper-status` |
   | BGP neighbor state | `openconfig- network-instance`, `openconfig-bgp` | `/network-instances/network-instance[name=default]/protocols/protocol[identifier=BGP][name=BGP]/bgp/neighbors/neighbor/state` |

3. Read the model names carefully. Three prefixes carry meaning:

   - `openconfig-*` — the standard model. Prefer these for portability.
   - `arista-*-augments` — extra leaves Arista adds on top of OpenConfig. Useful, but they tie your plan to this vendor.
   - `arista-*-deviations` / `*-notsupported-deviations` — places where the device departs from or omits OpenConfig. If a model you want appears only as a `notsupported-deviations` entry, expect missing leaves and plan an alternative.
