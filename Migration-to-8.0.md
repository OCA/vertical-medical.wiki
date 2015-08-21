# Renaming

## Generally

* oemedical into medical: all oe have been deleted
* relational fields renamed with "_id or _ids"
 
## Class

* **oemedical.hospital.ward** into **medical.hospital.room**
* **oemedical.hospital.building** into **medical.hospital.zone**

# Deleted

## fields into medical.hospital.room

* ac
* floor
* tv
* gender
* private_bathroom
* microwave
* guest_sofa
* internet
* bio_hazard
* refrigerator

# Major changes
## Generally
* _sql_constraints replaced by api.constrains
* a medical_zone can be a parent of another medical_zone and a hierachical relation take place with 
`bed --> room --> zone -->zone`
* Some views have been completely changed (take care of existing `XPATH`)
* Notions of name/code into `models` of `medical_his` have been reviewed with a proper Odoo's convention by setting the name as required