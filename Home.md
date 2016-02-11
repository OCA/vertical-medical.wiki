Welcome to the vertical-medical wiki!

OeMedical is a multi-user, highly scalable, centralized Electronic Medical Record (EMR) and Hospital Information System for Odoo (old openERP).

OeMedical provides a free universal Health and Hospital Information System, so doctors and institutions all over the world, specially in developing countries will benefit from a centralized, high quality, secure and scalable system.

OeMedical at a glance:

* Strong focus in family medicine and Primary Health Care
* Major interest in Socio-economics (housing conditions, substance abuse, education...)
* Diseases and Medical procedures standards (like ICD-10 / ICD-10-PCS ...)
* Patient Genetic and Hereditary risks : Over 4200 genes related to diseases (NCBI / Genecards)
* Epidemiological and other statistical reports
* 100% paperless patient examination and history taking
* Patient Administration (creation, evaluations / consultations, history ... )
* Doctor Administration
* Lab Administration
* Medicine / Drugs information (vademécum)
* Medical stock and supply chain management
* Hospital Financial Administration
* Designed with industry standards in mind
* Open Source : Licensed under AGPL

---
## Dependency Chain
                                                medical
                                                   |
                  |------------------------|-------------------------|-----------------------|----------------------|
               medical_physician          medical_pathology       medical_medicament   medical_pharmacy        medical_patient_dob
               |               |                       |                        |             |    |
       medical_physician_us    medical_appointment     medical_patient_disease  |             |    medical_pharmacy_us
                                                       |                   |    |             |
                           medical_patient_disease_allergy     medical_medication             |
                                                               |       |                      |
                                           medical_medication_us   medical_prescription       |
                                                                     |             |          |
                                               medical_prescription_us            medical_prescription_sale
                                                                                    |        |
                                                          medical_prescription_sale_crm    medical_prescription_sale_stock