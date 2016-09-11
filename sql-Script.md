
SELECT civicrm_contact.display_name,civicrm_contact.organization_name
FROM civicrm_contact
JOIN civicrm_case_contact ON civicrm_contact.id=civicrm_case_contact.contact_id
JOIN civicrm_case ON civicrm_case_contact.id=civicrm_case.id
where civicrm_case.status_id=1 and civicrm_contact.contact_type= "Individual"
