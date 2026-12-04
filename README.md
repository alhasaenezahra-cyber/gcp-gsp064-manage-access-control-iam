# Google Cloud – Manage Access Control with IAM (GSP064)

## Project Overview

In this guided Google Skills lab, I compared administrative and restricted identities, prepared Cloud Storage test data and investigated a role assigned to the wrong principal. The exercise focused on replacing broad project access with narrower storage permissions. The evidence covers two separate temporary projects.

## Tools & Technologies

| Tool or technology | Use in the lab |
| --- | --- |
| Google Cloud console and IAM | Inspected roles, compared permission boundaries and reviewed role assignments. |
| Cloud Storage | Prepared a test bucket and checked its settings and object list. |
| Cloud Shell and Google Cloud CLI (`gcloud`) | Identified as the intended method for verifying object listing. No execution output was supplied. |
| Google Skills | Recorded the overall lab assessment result. |

## Technical Skills Demonstrated

- Compared role assignments and identified the missing permission for editing a project’s IAM policy.
- Prepared Cloud Storage test data and reviewed the bucket configuration.
- Detected a role assigned to the administrative identity and selected the intended principal in the correction form.
- Distinguished a saved policy view, an unsaved change and access tests that still required evidence.

## Identity and Access Management

An IAM role groups permissions. A binding grants a role to a principal on a resource. I reviewed the role, principal and resource scope as separate parts of a policy change.

## Basic and Predefined IAM Roles

The console showed basic roles alongside legacy labels for Viewer, Editor and Owner. These roles cover broader project activities. The predefined Storage Object Viewer role (`roles/storage.objectViewer`) includes permissions to read and list objects within the grant’s scope. A project-level grant can apply to multiple buckets in that project. [Cloud Storage IAM documentation](https://docs.cloud.google.com/storage/docs/access-control/iam)

## Access Control and Permission Boundaries

In the exploration project, the restricted identity’s console indicated that granting project access required `resourcemanager.projects.setIamPolicy`. This shows the permission boundary for editing the project’s IAM policy. Reading or listing storage objects requires separate permissions.

## Cloud Storage Configuration

The storage captures show a bucket in the US multi-region using the Standard storage class. The console displayed its public access status as **Not public**. The bucket’s object list showed two text objects, including the uploaded sample.

## Role Assignment and Access Revocation

The intended IAM change was to remove the restricted identity’s broad Project Viewer role and grant narrower access for reading Cloud Storage objects. The available evidence does not establish that the Project Viewer removal was saved or that the restricted identity was denied access afterwards.

## Troubleshooting and Corrective Configuration

In the IAM configuration project, the saved policy view showed Storage Object Viewer on the administrative identity. A subsequent capture shows the intended restricted principal selected with Storage Object Viewer in the **Grant access** form before saving. A saved policy view and a test from the intended identity would establish whether the correction took effect.

## Original Access Control Architecture Diagram

![Separate evidence paths for the exploration and storage project and the IAM configuration project, with a separate row for unverified validation steps.](diagrams/iam-access-control.svg)

The diagram keeps the two temporary projects separate. It does not link the bucket shown in the storage captures to the IAM changes in the other project.

## Least-Privilege Security Analysis

Replacing Project Viewer with Storage Object Viewer limits the operations the role permits. Resource scope matters as well. Where a principal needs read access to one bucket, a bucket-level grant can limit access more precisely than a project-level grant. Reviewing existing and inherited bindings helps determine whether revoking one role removed the relevant access. [Managing IAM policies on Cloud Storage buckets](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions)

## Security Observations and Recommendations

- Confirm the signed-in identity, target principal, role and resource scope before saving an IAM change.
- Review the saved policy and any inherited grants that still apply.
- Test expected permitted and denied operations as the restricted identity against the same project and resource. Record both outcomes.

## Verified Assessment Result

The Google Skills lab interface shows **100/100** for **Manage Access Control with IAM (GSP064)**. The portfolio records the completion date as **27 November 2026**. The assessment and practical access checks are separate evidence.

## Evidence Scope and Limitations

| Evidence source | What it establishes |
| --- | --- |
| Exploration and storage project | The restricted IAM console required a project policy-edit permission. The storage console showed a non-public bucket with two text objects. |
| IAM configuration project | The saved policy showed Storage Object Viewer on the administrative identity. |
| IAM correction form | The intended restricted principal and role were selected before saving. The resulting policy was not captured. |
| Intended validation | A successful Cloud Shell object listing and a denied-access test after revocation were planned. No output was supplied for either check. |

## Key Lessons Learned

- Check the principal, role and resource before saving an IAM change.
- Verify the saved policy and test effective access separately.
- Keep evidence from different projects separate when describing outcomes.

## Verified Official Lab Reference

[Google Skills · Manage Access Control with IAM (GSP064)](https://www.skills.google/focuses/44159?locale=en&parent=catalog&path=31&qlcampaign=intro-labs-sm)

### Acknowledgements and Disclaimer

This portfolio documents my personal learning experience and practical skills developed through the Google Skills GSP064 guided hands-on lab.

This independent educational portfolio is not affiliated with, sponsored by or endorsed by Google.

All third-party trademarks and materials remain the property of their respective owners.
