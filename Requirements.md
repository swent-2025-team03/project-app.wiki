# System Requirements

## Split App Model
- Local storage for offline reports
- Profiles, history, and outbreak data stored in Firebase

## User Roles
- **Farmers:** submit reports, receive vet advice
- **Veterinary professionals:** review cases, escalate
- **Authorities:** monitor reports, manage crisis data

## Authentication & Endorsement
- **Veterinary professionals:** start as "not verified", authorities can verify
- **Farmers:** 
  - Can register independently → "non-endorsed"
  - Vet invitation codes can make account "endorsed"
  - Vet can confirm/refuse endorsement
- **Authorities:** oversee vet verification and endorsement networks

## Sensor Use
- Camera for photos
- GPS for outbreak localization

## Offline Mode
- Farmers and vets can create/review reports offline
- Auto-sync when back online
