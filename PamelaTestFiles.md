Pamela Test Files Layout
========================

In the `test/pamela` directory the following convention has been adopted for organizing test files:

* FILE.pamela - source that should **build** (and optionally **htn**)
* **IR/** - IR for source in the parent directory
  * FILE.ir.edn - IR corresponding to FILE.pamela
* **HTN/** - HTN info for source in the parent directory
  * FILE.TAG.root-task - HTN root-task for TAG
  * FILE.TAG.htn.edn - HTN file for TAG.root-task
  * FILE.TAG.tpn.edn - TPN file for TAG.root-task
* **regression/** additional PAMELA source
  * FILE.pamela - source that should **build** (and optionally **htn**)
  * **IR/** - IR for source in the parent directory
    * FILE.ir.edn - IR corresponding to FILE.pamela
  * **HTN/** - HTN info for source in the parent directory
    * FILE.TAG.root-task - HTN root-task for TAG
    * FILE.TAG.htn.edn - HTN file for TAG.root-task
    * FILE.TAG.tpn.edn - TPN file for TAG.root-task
* **errors/** - examples that *should* fail (to test error handling)
  * **IR/**
    * NOBUILD.pamela - NOT expected to **build**
  * **HTN/**
    * NOHTN.pamela - source which builds, but does not **htn**
    * NOHTN.root-task
* **pending/** - prospective grammar and (optionally) IR changes
  * NEW.pamela - source which does not yet build
  * **IR/**
    * NEW.ir.edn - proposed IR (optional)

