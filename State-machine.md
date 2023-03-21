```mermaid
stateDiagram-v2

 [*] --> record_created: 
 record_created --> record_completed: record_completion
 record_completed --> record_accepted: record_acception
 record_completed --> record_created: record_rejection
 record_accepted --> meeting_proposed: meeting_proposition
 meeting_proposed --> record_accepted: meeting_rejection
 record_accepted --> rejected: rejection
 meeting_proposed --> waiting_meeting: meeting_acception
 waiting_meeting --> record_accepted: meeting_absence
 waiting_meeting --> waiting_candidate: meeting_presence
 waiting_candidate --> closure: candidate_resignation
 waiting_candidate --> candidate_confirmed: candidate_confirmation
 candidate_confirmed --> waiting_creation: recruiter_confirmation
 candidate_confirmed --> rejected: rejection
 rejected --> closure: closing
 waiting_creation --> closure: closing
 waiting_creation --> waiting_training: account_creation
 waiting_training --> closure: closing
 closure --> [*]: destruction