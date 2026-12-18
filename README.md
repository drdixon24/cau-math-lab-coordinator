# CAU Math Lab Coordinator Tool

Clark Atlanta University, Department of Mathematical Sciences.

Address: https://drdixon24.github.io/cau-math-lab-coordinator/

The Math Lab coordinator uses this page to add tutors and sign the tutor list.
The tutor picks a password at the coordinator's desk; nobody sees or keeps it.
The coordinator signs the list with the coordinator's own key file and passphrase,
which stay on the coordinator's computer. The course websites (CMAT 104 to 113)
trust only a list signed with that key.

The page sends nothing anywhere: it has no network calls, and its security rule
(Content-Security-Policy) blocks any. It stores nothing in the browser.
