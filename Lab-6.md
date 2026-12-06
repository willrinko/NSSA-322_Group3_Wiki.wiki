# Activity 0 

## Figure 1

<img width="689" height="332" alt="Screenshot 2026-11-27 at 12 59 18 AM" src="https://github.com/user-attachments/assets/2a5b2dec-3d1a-4c46-87c0-e85ffaadff94" />

<img width="1052" height="738" alt="image" src="https://github.com/user-attachments/assets/f3df0448-0bbc-4683-9e65-25f2abc99499" />


# Activity 1 

## Figure 2 

<img width="1042" height="764" alt="image" src="https://github.com/user-attachments/assets/b99361bc-f67f-49fc-bd18-4504a0e5f7c8" />


## Figure 3 

<img width="1084" height="1056" alt="image" src="https://github.com/user-attachments/assets/bbf42627-b096-4518-9f26-e32449f990b4" />


# Activity 2

## Figure 4

<img width="1084" height="1234" alt="image" src="https://github.com/user-attachments/assets/fbdd9864-9adb-42ad-b14a-5731ccc0dc81" />

## Figure 5

<img width="1100" height="1218" alt="image" src="https://github.com/user-attachments/assets/61ab2f26-a23c-4e80-b3e4-4667a96c73ce" />

## Figure 6 

<img width="1564" height="1120" alt="image" src="https://github.com/user-attachments/assets/07f92fd6-a03e-42b6-ab61-a7803266a930" />

## Figure 7 

<img width="1600" height="757" alt="image" src="https://github.com/user-attachments/assets/aea369ec-e43d-44db-a437-702e32aa903f" />

## Figure 8

<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/52f0d6ee-4a4f-4940-a238-3df9dd1cf5c9" />

# Reflection Questions 

### Q1. What RPO and RTO did you declare on Tuesday, and does tonight’s restic timer actually meet them? If not, what is missing?

The Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss, while the Recovery Time Objective (RTO) defines the maximum acceptable recovery time. The restic timer meets the RPO if backups run successfully within the declared interval. However, meeting the RTO requires a timed restore test to confirm that data can be recovered within the required timeframe. Monitoring and backup failure notifications would also help ensure these objectives are consistently met.

### Q2. Why is a ZFS snapshot on TrueNAS not a substitute for restic on the web VM? When would you use each?

ZFS snapshots protect data already stored on TrueNAS but do not directly protect files stored locally on the web VM. Restic creates encrypted backups of selected files from the web VM and stores them on TrueNAS. We would use ZFS snapshots to recover NAS data from accidental deletion or modification and restic to recover files lost or damaged on the web VM.

### Q3. Why bind the container to 127.0.0.1 and publish it through Nginx instead of publishing :8088 to the world?

Binding the container to 127.0.0.1 prevents external clients from directly accessing port 8088. Publishing it through Nginx provides HTTPS encryption, centralized access control, and request logging while reducing the attack surface. This allows users to access the application securely through the reverse proxy without directly exposing the container.

### Q4. What would you add to the Ansible playbook before you trusted it in production (check mode, vault, tags, a second environment)?

We would add check mode support to preview changes, Ansible Vault to protect sensitive credentials, and tags to execute specific tasks when needed. We would also test the playbook in a separate staging environment and add proper error handling before deploying it to production.

### Q5. Look at Figure 10. Name the single host whose loss would hurt the most, and one concrete mitigation you did not have time to build

The idm01.group3l.com host would have the greatest impact because it provides centralized identity management, authentication, and DNS services. Its failure could affect multiple systems across the infrastructure. One mitigation would be to deploy a secondary FreeIPA replica with DNS services to maintain authentication and name resolution if the primary server fails.
