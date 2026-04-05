# import data pump export datapump are used to take backup of logical entity such as tablespace, schema, table

<img width="475" height="120" alt="image" src="https://github.com/user-attachments/assets/7d1aa074-f8e9-4967-b2a7-9be184ab93f5" />


<img width="734" height="244" alt="image" src="https://github.com/user-attachments/assets/5bd8d611-2621-41f9-9e88-661090e96ccc" />

'grant read, write on directory sha to system;'


'!expdp system/oracle directory=sha dumpfile=scott.dmp logfile=scott.log schemas=scott'

<img width="877" height="506" alt="image" src="https://github.com/user-attachments/assets/337239e1-545d-4c27-a764-2aa56197959e" />

# backup only emp table under scott schema

'!expdp system/oracle directory=sha dumpfile=emp.dmp schemas=scott.emp;'

# backup tablespaces user

'!expdp system/oracle directory=sha dumpfile=user.dmp tablespaces=users;'

<img width="1079" height="503" alt="image" src="https://github.com/user-attachments/assets/b827ec28-d266-4287-aaf7-173606ea3e81" />


# full backup

'!expdp system/oracle directory=sha dumpfile=full_orcl.dmp logfile=full_orcl.log full=y job_name=full_orcl;'


<img width="1231" height="319" alt="image" src="https://github.com/user-attachments/assets/ebef9fa4-9100-4118-9bce-b66d82beb7a8" />









