# HTN and TPN Plan Schemas

The representation of HTN's and TPN's are in the form of a "map of objects" (either in JSON or EDN).
The purpose of this page is to document the current and proposed schema for each of these plan formats.

Key:
* Slots that will not change are in **bold**
* Slots that will be removed are in ~~strikeout~~
* Slots that will be added are in **_bold italic_**
* FIXME: specify which keys are required

Longer term redesign

* Use conventional graph representation of "nodes" and "edges"?
   * Eliminate :incidence-set? *NOTE:* :edges recently changed to being a vector (from a set)
* Convert all sets to vectors?

## HTN Schema

Entry point now: :network
Proposed entry point: :meta 

* ~~:network~~ = keyword | This points the top level :htn-network (e.g. :net-1234)
* **_:meta_** = map | metadata object for this plan
   * **_:type_** = keyword | object type :meta 
   * **_:uid_** = keyword | The globally unique plan id (could be :htn-1234 or :plan-name)
   * **_:name_** = str | The plan name
   * **_:network_** = keyword | This points the top level :htn-network (e.g. :net-1234)
* **:net-1234** = map | :htn-network object
   * **:type** = keyword | object type :htn-network
   * **:uid** = keyword | object uid :net-1234
   * ~~:label~~ = str | The network name
   * **_:display-name_** = str | The network name
   * **:rootnodes** = #{keyword} | Task UIDs that start the network (HPT or HENPT) <br/>
A parallel network has multiple rootnodes, a sequence has one rootnode (which links to the next one..).
Note: the top level network is really a hack to have a network path to the top HEM.
* **:henpt-1234** = map | :htn-expanded-nonprimitive-task object
   * **:type** = keyword | object type :htn-expanded-nonprimitive-task 
   * **:uid** = keyword | object uid :henpt-1234
   * ~~:label~~ = str | The task name
   * **_:display-name_** = str | The task name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Edge UID's for this task (points to an HEM) <br/>
A parallel network has multiple rootnodes, a sequence has one rootnode (which links to the next one..).
Note: the top level network is really a hack to have a network path to the top HEM.
* **:hpt-1234** = map | :htn-primitive-task object
   * **:type** = keyword | object type :htn-primitive-task 
   * **:uid** = keyword | object uid :hpt-1234 
   * ~~:label~~ = str | The task name
   * **_:display-name_** = str | The task name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Edge UID's for this task (points to an HPT) <br/>
This slot is used to point to the next task in a sequence.
   * ~~:plantid~~ = keyword | The plant instance identifier
   * **_:plant-id_** = keyword | The plant instance identifier
   * **:plant-part** = str | The plant instance part
   * ~~:interface~~ = str | The plant instance interface (e.g. RMQ)
   * **_:plant-interface_** = keyword | The plant instance interface (e.g. RMQ)
   * **:name** = str | The task (e.g. method) name
   * **:args** = [str] | actual arguments for this task
   * ~~:argsmap~~ = {str str} | map of formal parameters to actual arguments
   * **_:args-mapping_** = [[str str]...] | vector of formal parameters to actual arguments
* **:hedge-1234** = map | :edge object
   * **:type** = keyword | object type :edge
   * **:uid** = keyword | object uid :edge-1234
   * **:end-node** = keyword | Terminal node UID
* **:hem-1234** = map | :htn-expanded-method object
   * **:type** = keyword | object type :htn-expanded-method
   * **:uid** = keyword | object uid :hem-1234 
   * ~~:label~~ = str | The HEM name
   * **_:display-name_** = str | The HEM name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Subordinate HEM UID's (points to HEMs) 

## TPN Schema

