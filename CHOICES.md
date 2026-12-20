# Architecture Decision Record





#### Image creation:





Image was created from Dockerfile. It was very similar to the Dockerfile from Chapter 5. 

1st a Buld Run, 2nd a Runtime. It was build as Multi-Stage and optimized LAyer Cahching. USER appuser was introduced as security measure



Healthcheck was introduced and check in the logs, that API Connection is healthy.





Another Image was created from Dockerfile.test to run the tests. Therefore the initale Image was kept light. 







#### Environments and Secrets:



.env file was created to manage environmental variables (as mentioned in chapter 6 it is good practice). For Github (also .env file does not belong here), I pushed the .env.example file for you to see, what actually was in there and used by the action workflow.  verdict\_api\_key.txt was created to securley keep API token. Later on, API token was deposited in Gihub under actions--> Secrets. 









#### Security Scanning and Vulnerability Management:



Production image was scanned using Trivy with the severity levels HIGH and CRITICAL.



The initial scan identified:



&#x20;   51 HIGH vulnerabilities in Debian operating system packages.



&#x20;   0 CRITICAL vulnerabilities.



&#x20;   0 detected vulnerabilities in the installed Python dependencies.





Details are stored in trivy-report.txt. 



Before it was actually 59 high vulnerabilities, but managed to remove a curl Installation from Dockerfile, which then decreased vulnerabilities to 51. At this point and considering the time I already spent on this Project, I will accept the 51 vulnerabilities and will go with the Project.



#### compose.yaml:



I was build very similar to the one in chapter 6.



Three Images and three container for qdrant, api and test. test was introduced as a profile to make it optional. All seven Integration Tests were successfuly. To be acknowledged in test-report.txt.



test container is waiting on api container which depends on qdrant container. I would say makes sense. API can only run, if Qdrant is healthy and vice versa, tests can only be run if API is healthy.





#### dockerwork.yaml:



Stored under .github/workflows

Will be executed each time a push happens on main branch.

using the temporary GITHUB\_TOKEN

Trivy runs with exit-code: 0, as explained previously, as I expect some high vulnerabilities.

I had some issues, and the workflow aborted several times. I had to add some API Logs to understand what the issues were. 





#### Uploaded Image:



https://github.com/TobiasIrmscher?tab=packages

https://github.com/TobiasIrmscher/verdict-api-docker-exam/pkgs/container/verdict-api

docker pull ghcr.io/tobiasirmscher/verdict-api:1.0.0







