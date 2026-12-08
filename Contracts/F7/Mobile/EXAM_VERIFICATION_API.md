# Exam verification API (F7.4, F7.5, F7.6)

All routes require a patient token (`PatientOnly`). The active account is the patient; a verified guardian acts through the existing account-switch flow. Dates are UTC.

## Read routes

- `GET /api/exam-files/patient/incoming?search=&type=Laboratory|Radiology|both` returns open submissions, their files, and `pendingSubmissionCount`. A pending file past 48 hours is returned as `Expired`; no storage reference is exposed.
- `GET /api/exam-files/patient/records?search=&type=Laboratory|Radiology|both` returns Verified files only, ordered by newest procedure date.
- `GET /api/exam-files/patient/submissions/{submissionId}` returns the verification page. It remains `200` after expiry and has `verificationExpired: true` plus disabled file actions.
- `GET /api/exam-files/patient/files/{fileId}` returns a Verified file’s record and processing status only.
- `GET /api/exam-files/patient/files/{fileId}/pdf` streams the original PDF only for a Verified file owned by the active patient. It records a download audit event.

Example submission response:

```json
{
  "submissionId": 42,
  "centerName": "مركز النور",
  "type": "Laboratory",
  "sentAt": "2026-12-07T08:00:00Z",
  "verificationDeadlineUtc": "2026-12-09T08:00:00Z",
  "verificationExpired": false,
  "linkedOrderId": null,
  "files": [{ "fileId": 7, "examName": "CBC", "procedureDate": "2026-12-06T00:00:00Z", "status": "Pending", "canAccept": true, "canReject": true }]
}
```

## Decision routes

- `POST /api/exam-files/patient/files/{fileId}/accept`
- `POST /api/exam-files/patient/files/{fileId}/reject` with:

```json
{ "confirmed": true }
```

The exposed file states are `Pending`, `Verified`, `NotAccepted`, and `Expired`. `NotAccepted` maps to the repository’s existing persisted `Rejected` enum value. A decision after the exact 48-hour deadline returns `410`; a final file or concurrency conflict returns `409`; `confirmed: false` returns `400`.

## Frontend rules

- Do not derive decision flags or the deadline from device time; use the supplied server values.
- A PDF is unavailable until status is `Verified`.
- The same `search` and `type` parameters apply independently to Incoming and Records.
