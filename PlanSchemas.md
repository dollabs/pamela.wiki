# HTN and TPN Plan Schemas

The representation of HTN's and TPN's are in the form of a "map of objects" (either in JSON or EDN).
The purpose of this page is to document the current and proposed schema for each of these plan formats.

## Key:
* Slots that will not change are in **bold**
* Slots that will be removed are in ~~strikeout~~
* Slots that will be added are in **_bold italic_**
* Keys are required unless tagged with *(opt.)*

## Notes
* argval is a symbol | boolean | string | number | safe-keyword

## Longer term redesign
* Use conventional graph representation of "nodes" and "edges"?
* **What is unconventional about our current graph representation?**
* Conventional graph representations have collections of [edges and nodes](http://aysy.lu/loom/loom.graph.html#var-Graph) (vs. edge references on nodes and node references on edges)
   * Eliminate :incidence-set?
   * **Why would we willy nilly eliminate something that is serving a useful purpose?**
   * **No.** This is included by design. In absence of incidence-set, all the code/modules that needs to work with graphs will be forced to implement their own version of finding incidence set for each node. This will be waste of time and resources !! 
   * Realize this is a proposal for the *future*: if we have a conventional graph representation then we can use standard tools to find things like incident edges.
* Convert all sets to vectors?
   * *NOTE:* :edges recently changed to being a vector (from a set)
   * **Why would we willy nilly change _all sets_ to vectors when the sets are serving useful purpose?**
   * **No.** edges recently changed to being vector in HTN representation because we needed  ordering relation on them. However care must always be taken that the vector does not has duplicate elements. Changing rest of the edges to vectors will force us to write extra code to detect duplicate elements without any benefit.
   * Again this is a *future* proposal. In this way edges would no longer need an :order slot. The 'useful purpose' for the static file representation as a set isn't clear as a vector can easily be converted to a set for set operations.

## HTN Schema

Entry point now: :network, Proposed entry point: :meta 

* ~~:network~~ = keyword | This points the top level :htn-network (e.g. :net-1234)
* **_:meta_** = map | metadata object for this plan
   * **_:type_** = keyword | object type :meta 
   * **_:uid_** = keyword | The globally unique plan id (could be :htn-1234 or :plan-name)
   * **_:name_** = str | The plan name
   * **_:network-id_** = keyword | This points the top level :htn-network (e.g. :net-1234)
   * **_:tpn-plan_** *(opt.)* = keyword | Plan UID of the corresponding TPN :tpn-1234
* **:net-1234** = map | :htn-network object
   * **:type** = keyword | object type :htn-network
   * **:uid** = keyword | object uid :net-1234
   * ~~:label~~ = str | The network name
   * **_:display-name_** = str | The network name
   * **:rootnodes** = #{keyword} | Task UIDs that start the network (HPT or HENPT) <br/>
     A parallel network has multiple rootnodes, a sequence has one rootnode (which links to the next one..).
     Note: the top level network is really a hack to have a network path to the top HEM.
   * ~~:parentid~~ *(opt.)* = keyword | UID of the parent HEM
   * **_:parent-id_** *(opt.)*= keyword | UID of the parent HEM
* **:henpt-1234** = map | :htn-expanded-nonprimitive-task object
   * **:type** = keyword | object type :htn-expanded-nonprimitive-task 
   * **:uid** = keyword | object uid :henpt-1234
   * ~~:label~~ = str | The task name
   * **_:display-name_** = str | The task name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Edge UID's for this task (points to an HEM) <br/>
     A parallel network has multiple rootnodes, a sequence has one rootnode (which links to the next one..).
     Note: the top level network is really a hack to have a network path to the top HEM.
   * ~~:parentid~~ *(opt.)* = keyword | UID of the parent network
   * **_:parent-id_** *(opt.)*= keyword | UID of the parent network
* **:hpt-1234** = map | :htn-primitive-task object
   * **:type** = keyword | object type :htn-primitive-task 
   * **:uid** = keyword | object uid :hpt-1234 
   * ~~:label~~ = str | The task name
   * **_:display-name_** = str | The task name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Edge UID's for this task (points to an HPT) <br/>
     This slot is used to point to the next task in a sequence.
   * ~~:plantid~~ *(opt.)* = keyword | The plant instance identifier
   * **_:plant-id_** *(opt.)* = keyword | The plant instance identifier
   * **:plant-part** *(opt.)* = str | The plant instance part
   * ~~:interface~~ *(opt.)* = str | The plant instance interface (e.g. RMQ)
   * **_:plant-interface_** *(opt.)* = keyword | The plant instance interface (e.g. RMQ)
   * **:name** = str | The task (e.g. method) name (use **:display-name** if provided)
   * **:args** = [argval] | actual arguments for this activity
   * ~~:argsmap~~ = {str argval} | map of formal parameters to actual arguments
   * **_:args-mapping_** = [[str argval]...] | vector of formal parameters to actual arguments
   * ~~:parentid~~ *(opt.)* = keyword | UID of the parent network
   * **_:parent-id_** *(opt.)*= keyword | UID of the parent network
* **:hedge-1234** = map | :edge object
   * **:type** = keyword | object type :edge
   * **:uid** = keyword | object uid :edge-1234
   * **:end-node** = keyword | Terminal node UID
   * **:edge-type** *(opt.)* = keyword | Either :choice or :parallel (default if unspecified)
   * **:order** *(opt.)* = int | Order of this edge from parent (starting at 0)
   * ~~:label~~ *(opt.)* = str | Name of this edge (typically the order)
   * **_:display-name_** *(opt.)* = str | Name of this edge (typically the order)
* **:hem-1234** = map | :htn-expanded-method object
   * **:type** = keyword | object type :htn-expanded-method
   * **:uid** = keyword | object uid :hem-1234 
   * ~~:label~~ = str | The HEM name
   * **_:display-name_** = str | The HEM name
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this object
   * **:edges** = [keyword] | Subordinate HEM UID's (points to HEMs) 
   * ~~:parentid~~ *(opt.)* = keyword | UID of the parent HENPT
   * **_:parent-id_** *(opt.)*= keyword | UID of the parent HENPT
   * **:args** = [argval] | actual arguments for this activity
   * **_:args-mapping_** = [[str argval]...] | vector of formal parameters to actual arguments

## TPN Schema

Entry point now: :network-id, Proposed entry point: :meta 

* ~~:network-id~~ = keyword | This points the top level :network (e.g. :net-1234)
* **_:meta_** = map | metadata object for this plan
   * **_:type_** = keyword | object type :meta 
   * **_:uid_** = keyword | The globally unique plan id (could be :tpn-1234 or :plan-name)
   * **_:name_** = str | The plan name
   * **_:network-id_** = keyword | This points the top level :network (e.g. :net-1234)
   * **_:htn-plan_** *(opt.)* = keyword | Plan UID of the corresponding HTN :htn-1234
* **:net-1234** = map | :network object
   * **~_:tpn-type_~** = keyword | object type :network 
   * **_:type_** = keyword | object type :net-1234
   * **:uid** = keyword | object uid :net-1234
   * **:begin-node** = keyword | UID of the begin node
   * **:end-node** *(opt.)* = keyword | UID of the end node
* **:tc-1234** = map | temporal-constraint object
   * **~_:tpn-type_~** = keyword | object type :temporal-constraint
   * **_:type_** = keyword | object type :temporal-constraint
   * **:uid** = keyword | object uid :tc-1234
   * **:bounds** =  bound *or* lvar | constraint bounds, where
      * bounds = [number number-or-:infinity]
      * lvar = {:type :lvar, :name str, :default *(opt.)* bounds}
   * **:end-node** = keyword | UID of the end node
   * **:between** *(opt.)* = between | Annotation of between from PAMELA source, where
      * between = [keyword keyword] | from label -> to label
   * **:between-ends** *(opt.)* = between | Annotation of between-ends from PAMELA source
   * **:between-starts** *(opt.)* = between | Annotation of between-starts from PAMELA source
* **:costle-1234** = map | = cost<=-constraint object
   * **~_:tpn-type_~** = keyword | object type :cost<=-constraint
   * **_:type_** = keyword | object type :cost<=-constraint
   * **:uid** = keyword | object uid :costle-1234
   * **:value** =  number | cost constraint
   * **:end-node** = keyword | UID of the end node
   * **:between** *(opt.)* = between | Annotation of between from PAMELA source, where
   * **:between-ends** *(opt.)* = between | Annotation of between-ends from PAMELA source
   * **:between-starts** *(opt.)* = between | Annotation of between-starts from PAMELA source
* **:rewardge-1234** = map | = reward>=-constraint object
   * **~_:tpn-type_~** = keyword | object type :reward>=-constraint
   * **_:type_** = keyword | object type :reward>=-constraint
   * **:uid** = keyword | object uid :rewardge-1234
   * **:value** =  number | reward constraint
   * **:end-node** = keyword | UID of the end node
   * **:between** *(opt.)* = between | Annotation of between from PAMELA source, where
   * **:between-ends** *(opt.)* = between | Annotation of between-ends from PAMELA source
   * **:between-starts** *(opt.)* = between | Annotation of between-starts from PAMELA source
* **:act-1234** = map | = :activity object
   * **~_:tpn-type_~** = keyword | object type :activity
   * **_:type_** = keyword | object type :activity
   * **:uid** = keyword | object uid :act-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this activity
   * **:end-node** = keyword | UID of the end node
   * **:label** *(opt.)* = keyword | Label for between
   * **:sequence-label** *(opt.)* = keyword | Label for between (on a sequence)
   * **:sequence-end** *(opt.)* = keyword | UID for the end node (in a sequence)
   * ~~:command~~ *(opt.)* = str | The activity (e.g. method) name (deprecated)
   * **:name** *(opt.)* = str | The activity (e.g. method) internal name (e.g., for plant interface invocations).  For display to the user, use **:display-name** if provided.
   * **_:display-name_** *(opt.)*= str | The activity name to be displayed to the user.
   * **:cost** *(opt.)* = number | The activity cost
   * **:reward** *(opt.)* = number | The activity reward
   * **:controllable** *(opt.)* = boolean | true if the activity is controllable
   * **:non-primitive** *(opt.)* = boolean | true if the activity is non-primitive (default to primitive)
   * **:order** *(opt.)* = int | Order of this edge from parent (starting at 0)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:htn-node** *(opt.)* = keyword | UID of the corresponding HEM :hem-1234
   * ~~:plantid~~ *(opt.)* = keyword | The plant instance identifier
   * **_:plant-id_** *(opt.)* = keyword | The plant instance identifier
   * **:plant-part** *(opt.)* = str | The plant instance part
   * ~~:interface~~ *(opt.)* = str | The plant instance interface (e.g. RMQ)
   * **_:plant-interface_** *(opt.)* = keyword | The plant instance interface (e.g. RMQ)
   * **:args** = [argval] | actual arguments for this activity
   * ~~:argsmap~~ = {str argval} | map of formal parameters to actual arguments
   * **_:args-mapping_** = [[str argval]...] | vector of formal parameters to actual arguments
* **:na-1234** = map | = :null-activity object
   * **~_:tpn-type_~** = keyword | object type :null-activity
   * **_:type_** = keyword | object type :null-activity
   * **:uid** = keyword | object uid :na-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this null-activity
   * **:end-node** = keyword | UID of the end node
   * **:label** *(opt.)* = keyword | Label for between
   * **:cost** *(opt.)* = number | The activity cost
   * **:reward** *(opt.)* = number | The activity reward
   * **:probability** *(opt.)* = number | Probability (for a choice)
   * **:guard** *(opt.)* = guard | Guard condition (for a choice)
   * **:order** *(opt.)* = int | Order of this edge from parent (starting at 0)
   * **:number** *(opt.)* = [...] | Position in the graph
* **:delay-1234** = map | = :delay-activity object
   * **~_:tpn-type_~** = keyword | object type :delay-activity
   * **_:type_** = keyword | object type :delay-activity
   * **:uid** = keyword | object uid :delay-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this null-activity
   * **:end-node** = keyword | UID of the end node
   * **:label** *(opt.)* = keyword | Label for between
   * **:cost** *(opt.)* = number | The activity cost
   * **:reward** *(opt.)* = number | The activity reward
   * **:order** *(opt.)* = int | Order of this edge from parent (starting at 0)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:controllable** *(opt.)* = boolean | true if the delay-activity is controllable
   * **:order** *(opt.)* = int | Order of this edge from parent (starting at 0)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:htn-node** *(opt.)* = keyword | UID of the corresponding HEM :hem-1234
* **:node-1234** = map | = :state node object
   * **~_:tpn-type_~** = keyword | object type :state
   * **_:type_** = keyword | object type :state
   * **:uid** = keyword | object uid :node-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this node
   * **:activities** = #{keyword} | UIDs of activities associated with this node
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this node
   * **:end-node** *(opt.)* = keyword | UID of the end node **NOTE:** This should _only_ be present if this node is the beginning of a sequence and then the **:end-node** should point to the end of the sequence (per #105).
   * **:label** *(opt.)* = keyword | Label for between
   * **:cost<=** *(opt.)* = number | The node cost constraint
   * **:reward>=** *(opt.)* = number | The node reward constraint
   * **:label** *(opt.)* = keyword | Label for between
   * **:sequence-label** *(opt.)* = keyword | Label for between (on a sequence)
   * **:sequence-end** *(opt.)* = keyword | UID for the end node (in a sequence)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:htn-node** *(opt.)* = keyword | UID of the corresponding HEM :hem-1234
* **:node-1234** = map | = :c-begin node object
   * **~_:tpn-type_~** = keyword | object type :c-begin
   * **_:type_** = keyword | object type :c-begin
   * **:uid** = keyword | object uid :node-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this node
   * **:activities** = #{keyword} | UIDs of activities associated with this node
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this node
   * **:end-node** *(opt.)* = keyword | UID of the end node
   * **:probability** *(opt.)* = number | Probability (for a choice)
   * **:cost<=** *(opt.)* = number | The node cost constraint
   * **:reward>=** *(opt.)* = number | The node reward constraint
   * **:label** *(opt.)* = keyword | Label for between
   * **:sequence-label** *(opt.)* = keyword | Label for between (on a sequence)
   * **:sequence-end** *(opt.)* = keyword | UID for the end node (in a sequence)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:htn-node** *(opt.)* = keyword | UID of the corresponding HEM :hem-1234
* **:node-1234** = map | = :c-end node object
   * **~_:tpn-type_~** = keyword | object type :c-end
   * **_:type_** = keyword | object type :c-end
   * **:uid** = keyword | object uid :node-1234
   * **:constraints** *(opt.)* = #{keyword} | UIDs of constraints associated with this node
   * **:activities** = #{keyword} | UIDs of activities associated with this node
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this node
   * ~~:begin~~ *(opt.)* = keyword | UID of correspoding begin node
   * **_:begin-node_** *(opt.)* = keyword | UID of correspoding begin node
   * **:probability** *(opt.)* = number | Probability (for a choice)
   * **:number** *(opt.)* = [...] | Position in the graph
* **:node-1234** = map | = :p-begin node object
   * **~_:tpn-type_~** = keyword | object type :p-begin
   * **_:type_** = keyword | object type :p-begin
   * **:uid** = keyword | object uid :node-1234
   * **:constraints** = #{keyword} | UIDs of constraints associated with this node
   * **:activities** = #{keyword} | UIDs of activities associated with this node
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this node
   * **:end-node** *(opt.)* = keyword | UID of the end node
   * **:cost<=** *(opt.)* = number | The node cost constraint
   * **:reward>=** *(opt.)* = number | The node reward constraint
   * **:label** *(opt.)* = keyword | Label for between
   * **:sequence-label** *(opt.)* = keyword | Label for between (on a sequence)
   * **:sequence-end** *(opt.)* = keyword | UID for the end node (in a sequence)
   * **:number** *(opt.)* = [...] | Position in the graph
   * **:htn-node** *(opt.)* = keyword | UID of the corresponding HEM :hem-1234
* **:node-1234** = map | = :p-end node object
   * **~_:tpn-type_~** = keyword | object type :p-end
   * **_:type_** = keyword | object type :p-end
   * **:uid** = keyword | object uid :node-1234
   * **:constraints** *(opt.)* = #{keyword} | UIDs of constraints associated with this node
   * **:activities** = #{keyword} | UIDs of activities associated with this node
   * **:incidence-set** = #{keyword} | Set of UIDs for edges which point to this node
   * ~~:begin~~ *(opt.)* = keyword | UID of correspoding begin node
   * **_:begin-node_** *(opt.)* = keyword | UID of correspoding begin node
   * **:number** *(opt.)* = [...] | Position in the graph
