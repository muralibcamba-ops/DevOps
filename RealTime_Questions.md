𝐑𝐎𝐔𝐍𝐃 𝟏 - 𝐓𝐞𝐜𝐡𝐧𝐢𝐜𝐚𝐥 𝟏
1. Linux load is high, but CPU usage is low. Why?
2. Pipeline succeeds, but production serves the old build. Debug it.
3. How do you troubleshoot intermittent DNS and network failures?
4. Design a secure CI/CD pipeline with automated rollback.
5. How do you eliminate configuration drift across environments?

𝐑𝐎𝐔𝐍𝐃 𝟐 - 𝐓𝐞𝐜𝐡𝐧𝐢𝐜𝐚𝐥 𝟐
1. How do you recover Terraform state after a failed apply?
2. How do you handle manual production changes without losing Terraform state?
3. Kubernetes Pods are healthy, but p99 latency spikes. Why?
4. How do you debug recurring Kubernetes node failures?
5. Design multi-AZ AWS infrastructure with disaster recovery.
6. AWS costs rise 40% without traffic growth. Find the cause.

𝐑𝐎𝐔𝐍𝐃 𝟑 - 𝐒𝐞𝐧𝐢𝐨𝐫-𝐋𝐞𝐯𝐞𝐥 𝐒𝐜𝐞𝐧𝐚𝐫𝐢𝐨𝐬
1. Production is down with thousands of alerts. What do you do first?
2. How do you reduce deployment failures without slowing releases?
3. Plan a zero-downtime database migration with rollback.
4. A critical vulnerability is found in a running container. What next?
5. How do you prevent cascading failures from a failing downstream API?
6. How do you stop recurring incidents through SRE practices?

# DevOps Interview Questions

> GitHub-ready Markdown transcription of the 21-page illustrated PDF, **Devops_Basic_Interview_questions.pdf**.
> The original is image-based; OCR may contain errors, particularly in code snippets, commands, and tables. Verify commands before running them.

## Table of Contents

1. [DevOps Fundamentals](#1-devops-fundamentals)
2. [Linux Fundamentals](#2-linux-fundamentals)
3. [Git + GitHub](#3-git--github)
4. [CI/CD Fundamentals](#4-cicd-fundamentals)
5. [Jenkins Fundamentals](#5-jenkins-fundamentals)
6. [Jenkins Pipelines](#6-jenkins-pipelines)
7. [Docker Fundamentals](#7-docker-fundamentals)
8. [Docker Advanced](#8-docker-advanced)
9. [Kubernetes Fundamentals](#9-kubernetes-fundamentals)
10. [Kubernetes Advanced](#10-kubernetes-advanced)
11. [AWS + Cloud Computing](#11-aws--cloud-computing)
12. [Infrastructure as Code](#12-infrastructure-as-code)
13. [Ansible + Configuration Management](#13-ansible--configuration-management)
14. [Monitoring + Logging](#14-monitoring--logging)
15. [Networking + Security](#15-networking--security)
16. [DevSecOps + Pipeline Security](#16-devsecops--pipeline-security)
17. [Deployment Strategies](#17-deployment-strategies)
18. [Troubleshooting + Real Scenarios](#18-troubleshooting--real-scenarios)
19. [GitOps + Modern DevOps Tools](#19-gitops--modern-devops-tools)
20. [Real-World Scenarios + Final Revision](#20-real-world-scenarios--final-revision)

---

## 1. DevOps Fundamentals

*DevOps, lifecycle, culture, principles*

py (DevOps. lect, culture, principles) -  

- (Fis 567 de  
Ans: DevOps 1s a set of practues tools and a calture Bud Release |  
that combines software development (Dev) and ge p>  
IT operations \Ops) to deliver hugh quaitty software  
faster and more reliably 1! focuses on automation, |  
colluboration and continuous improvement  

- | What is the DevOps Lifecycle 7 |  

Ans: The DevOps lifecycle includes continuous stages  
from development lo production with feedback  
and automation af every step  

Coen Jc J oad Jk {ime {ty J (Opes J [rir  

* Requrements  « Develop « Lint test = Package = Deploy to emv «Run appication  » Logs  

* Planung * Version corral» arbifucts © integration fest « Versioning « Automation * Monage nfra = Melrics  

- (oliahoration  « Code review» Autematien ow dewurity test ® Approvals * Follback o Ensure uptime» Alerts  

- | What is the difference between DevOps and Agile ?  

Ans: li | ‘Agile + Devs Together :  
F _ age be =p + 2 Agite nelps mn building i  
Focus Development process , evelopment = - Operations features faster.  
je Deuver features faster : pe and operate soft  fusher | | 2] Devps hetps in deploy  
Scape Prmariy deveiopment, leam : Dev + Ops leans teams (end fo-end) and operating those features  
Man Practices | Lteratwe develwpment _crum | Automation IAD infrastructure faster and rebably  
. Kansan jg code momtoring + Together they ename continuous  
Outzame Faster apwelupment cycles Faster and more velible deylognents  deluery of value to customers  

- [What are the key principles of DevOps ?  

Ans: The man prncyles of DevOps are Key Principles (Surmary)  
€ Collaboration - Breaks suos between devetoument und operations lal ©, ®] ;  

- Automation - Automate ould. test, depioyment and wtrastructure  
4 Continuous Integration and Continuous Delivery - Frequent and rewable reweases.  

prove  
@ Monitoring and Feedback — Collect feedback from production and urprove comtinunusly BE 0) all  
- Infrastructure as Code Manage wprastructure using code  

Automation vonfinuaus  
Lom  

- Security (DevSecOps) - Integrate security at every stage Infastucure Seaurity Sloman  
0) Tet « 0 ole pr a gravy to customers 2 taster tme to market  
- Improves collaboration betwee: development and aperations teams (J improved wolluborat.on  
- Reduces manual work through automation (A tiger deployment frequency  
- lrcreases depogment frequency and relutuily, © Reduced fuduse rate  
- Helps quik recovery from fastures (A Better system relunlily  
- Trmproves system monitoring and performance (BD Scaiabibly and flexchiizty  
- Meets business needs faster and ques betler ustomer satisfaction [A Increased customer sabrsfaction  


[Back to top](#devops-interview-questions)

---

## 2. Linux Fundamentals

*Commands, permissions, processes, troubleshooting*

(Commands, permissions, processes, troubleshooting)  

- (What is Lin 7  

- Liu is an open-source, Unix-like operating system  
used in servers, cloud, DevOps and production environments  

- It is stable, secure lightweight and hughly customizable 1 1 1 )  
- Most cloud servers (AWS, Azure, GCP) use Linux (eg. lbuntu. /bin fete /home fod Just tmp  
CentOS, Amazon Linux; tessemun {config 1user user “temporary  
biearies) files] programs) files)  

- (Cos Ts Got  

fies) =  

Command | 7 Command Permission Types  
is  Lict fies and directors nano © Edr 56 (simple edier] o Read (1) = 4  
pwd , Prt current directory wim , Bait fie (advances editor)’ Wide (w) = 2  
<d , Change duectory shmoa _ Change file permussions Wile (w) = <  
mkie Create a new drectory chon Change fie ownsmshp @ Execute () = 1  
mde Remove empty dinctory df h | Chace disk spe  
towh Create @ new fle , du -sh | Check directory sue  
Pp Copy fi files or directories tar Lreatefextract arctuve  
my Move or rename fies ops "View runny processes  
m | Reme fies or awertones | top + Monutor processes (interactve)  
cat * View fue content ait Termsale a process  
less "Vew file with paginatun ping + Chek network connectivity  
head now first 10 Lines curt Make HTTP requests  
tal Snow last 10 wes "wget  Dwinload fies  
pu "Search tect n fies "sp Copy files between servers  
[2 "Fid fies and dreckores ssh  Comect to remote server  

5 0 (Fos  

- Each file has an owner and a grow  
- Use chown i: change ownership  

chown user-group file. txt |  

Example. chow: abuntcubuntu app loa  

0x Disk & Memory Commands |  

A process 5 a runing program  
Every process has a ungue Process ID (PID)  

Useful commands Process States (common)  
ps a : rl Frese — i : : } rd |  
ps . process list .  
top Rear-tme process mentoring i olh- Sontag be id |  
htop Interactive proves oambonng | | 9. i  
Kill <PID> | fermnate @ process : i: Sed. |  
kill -9 <PIB> Force kl a arocess | EA bs nat  
: _f i ;  

]  

Fe Ct I  

du -sh <dir> Check drectory suze  
| free h "Check memory usage  
top /ttep  Monbor CPU ard memory  

vmstat System performance stats  
estat Dik UO statist  

uname -a System information  
, in CPU snformation  

le fash block devices  

Show maawnzed fle systems  

0 Tips |  

Us tab for auto-compiebion.  

Use man <command> fo rewd manual  
Use history to see previous commands  
Use 1 to run tast command  

Use ctrl + ¢ Wo stor a umning ommard  

Sis  
find large Hles  

Service nal. runny systeect] status services  
Journalctl -xe  

Permission dered fs -1, chmod, chawn  

Carnet comect to server ping, ssh -v, check security group  

Stow server top, 1ostat, vmstat chek logs  

Fina urge fies Find / -type f -size +160M  

Cheuk pen ports "netstat tuln | grep <port>  

ss -tuln  

Marugng servers m ANS 7 Azre ¢ i  
Checking log oo and troubleshooting production ssues  
Managing flle permissions for deployment scripis  
Monlirng system rescurres (CPU, memory, disk)  
Kilbng stuck processes during deployments  


[Back to top](#devops-interview-questions)

---

## 3. Git + GitHub

*Branching, merging, conflicts, pull requests*

) ~ (Branching, | Mer, rging, Confli licts, Pull Requests)  

0 (Esa) © (Wis 6)  

Ans. Git 5 a distriouted version control system. Ans. Gib is a clout platform thal uses fit  
- It naps you track changes on your coae. oliabarate o It helps developers mast thew code. Teen  
wih others ara mange dfferens versions changes. manage projects and colisborate  
- 4s fast, secure and wazly aed in the deveicpment 1 ® 1t also provides features ike pull requests,  
world git sues actions and Get Pages GitHub  
3] © Git Workflow  
Ans. Git has 3 man areas.  
Working odd gt comma | Local Reposttory | yd push  
Directory (you hstory) Remote Repasitory  
(uour fies) (Gata)  

- Erondhurg )  

Ans Brancrung helps you work an different features  
Resend o indepersfently without affecting the mau cods  
Inctalize a new repository ® The man brunch s usualy called man or master  
Clone a repository  

Check stabus oF changes  

!  

i Stage all charges i {sgt branes cremte brash |  

. & * ! { H  

| get commit -m msg’| Commit changes with message i bgt sneodt oh coranchy  

| git push Push changes to remote } lL of mre dn. mere Bh  
gt putl Fetun ana merge changes : | N  

- ; : 1 [+ git branch ddraadk> detete branch  

git log + View ommt hustory | !  

"gt branch " bust branches "| @ emma) bs  

.  
| git cherkout <branch>’ Sith to a branch | Ans: Merging comines changes from efferent branches  

o It can be done using git merge or pull request  
+ tn Gitthib)  

- (Conflicts }  

Ans. o Conflacts happen when buns branches modify be same  
fine on a tae Ans: A pul t L he  
o Git stops the merge ard shows the wonflict afin ha  
- You need. to manually resolve it, then commit the changes. o If allows code remew. discussion and merge  
oto the man branch  
- is wily wel in Gibb for collaboratun  

rns || 8 HF —& — A —  

323223 bearch-oame L Create Commit Merge  
Branch Fol & Pun a Fe |  

@ Den the Fur ana tect the aonflice markers  
- Edt the fie al beep the corset changes |  
- Run yr ada  

- Rue qt commit = “Resolved ronfici®  

[EE | “Real wld Ene  

Some important features I, You are working an a new feature i  

o Repositinies o bogs r commt messages } You create a branch, make changes |  

» We meaningful branch name: Pod ve |  

» Issues » Wik + Aluays pul before puny - Yt open a pull request. get code reviewed |  

a Bill requests * Giltb Pages « Resolve conflicts carefully i ! and er merge it inte moa |  
o Autions (UCD) @ Sewwrity lependciet]  o Lise pull requests for team collaooraien | Ths os the real flow used in most  

t | tompanies and open source proets |  

[Back to top](#devops-interview-questions)

---

## 4. CI/CD Fundamentals

*CI vs CD, pipelines, automation*

(CT vs CD, pipelines, automation)  
automate the software develcpment and  
automaticaly building and testing code Code Buld Test Package oy Monier  

@(WhatisCl/CD?] os Fg rr  
deptoyment process  
o CD {Continuous Deuvery/Deplogment) focuses | Commil «n [tos] [90] yr D) (CD)  

Ans: ® CT/CD 5 a set of practices and tools to |  
2  
» CI {Contuwous Integration} focuses on ' -- 9]  
on automatically releasing the code to different ! |  

environments. mmm mem me em  
Q (T=)  
[7 Aspect Continuous Integration (CI) | Continuous Delivery (CD) Continuous Deployment (CD)  
! Meanng Automatically buld and | Automatically release Automatically depioy code  
|  

test code on commit code lo staging/procuztion to production (no manual |  
BR  (manzal approval} , approval) .  
Focus fou ond test "Relea CR iomatn |  
Trigger After successful bud and test Aer successful ld and test.  
Deployment | No. deployronl Manual deployment bo production "Automatic deployment to production  
Goal | Catch wsues early Prepare for production Faster and fully automated reteases |  

3) What is a CI/CD Pipeline ? | “7777 Toi Piosioe Stages ToT :  

Ans. A C1/(D pipeline 15 an aulomated workflow  
that bids, tesis ond deploys yeur application Deploy Monstor  
whenever there 1s a code change. —, ~ Pi = { (to Dev Stagng/ [| (loge 8  

It ensures faster reliable and consistent (Prod) Aerts) |i  
releases [EE PE  
pipeline { i (yp) =  
agent any i  
stages { 1 Cod ;  
Pecan i . Jenkins Buld & Test Build Delo to  
Steps | git httos / github compuser repuga || ipeline Drage Server/Cluster  
]  
steps { sh rpm natuit © (Benefits of CT/CD Tools Used in C1/CD  
i Ans Jerkins  
stage Test) | « Taster and more frequent releases  
ome dan em tet o Automates manual work Qe, Gittub Actuns  
stagol Deouay * | © Reduces human errors asa  
steps { sh docker buld +t myaps | © Improves code quattty with aitomated testing  
I o Early defection of ses DO watt  
! © Conustent and reliodle deotoyments  
! + Balter collaborator between development | 4 Az Dope  
and operations eee  
16 © (Feu Pos 7 Terven Tis.  
Scenario - A devecper pushes code to GitHub Jenkins automatically o T= buld « rest. ID = releaseragpioy  

bulds the code, runs tests crees a Docker mage and deploys  

P, ed and reabi  
it to u Kubernates cluster elns inp peed on y  

Mutoated. testing 1s a key part of CLAD  

.  
.  
- Different too can be used { Jenks. GtHub Actions. sitlat CJ)  
0 - dp By © Deployment strategies blue qreen. canary, rolling  
- Morning ana rollback are unportant  
Push Code Buld & Test Budd Image Deploy to KBs ® Know how to trubleschoot pipeline fuilares  


[Back to top](#devops-interview-questions)

---

## 5. Jenkins Fundamentals

*Architecture, jobs, plugins, agents*

[5] [Jenkins  

- (Architecture,  

- (What is Jerks 7}  

Ans: o Jenks 15 an open-sourte automation server  
used for Continuous [ntegratuon and  
Contuwous Delivery (CLACD)  

- lt helps to automatically bud, test ana  
deploy applcations.  

- [t supports many pugs and can be  
extended for almost any toal or technoiogy  

@ It is wel used in Devps for automating  
sofiware development lifecycle  

- (Key Festures of Tnkis |  
Ans:  

: ® Open source and fiee  

o tasy to install ana configure  

- Supports hundreds of plugms  

- Distributed buld using agents  

» Supports multiple version comrol systems (Git SVN)  
. n with tools ike Docker. Kubemeres. Maven. etc.  
Pipeline as Cade {Jenkensfile)  

- Strong community support  

|  
|  

Jobs, Plugins, Agents) - —  

configuration  

Agent (Node)  

+ executes buid jobs  

Jenkins Home  

= sere configuration.  

gb detats plugs  
ns - add new  

fealures  

JL - web ecfaie  

For managing sobs  

Agent (Node 2)  
(Bud Tes)  

(Cepiog)  

- [enkins Tnstallotion (Basic Steps) Tastaltion { Jenkins Installation (Basic_Steps) | =  
Ans @ Lutall Java (Jenkins recures Jawa) | java —version  

- Download Jerins pesiage  
- Add Jenks repository  
- lnsall Jerkins  

- Sto Jenks serve ute systema] start enkns  
- Erotic auto tart [ods systomell enable jens |  

@ Access Jenkine on browser nttp ey server w2 8080 |  

a —  
oie  

debsenk.ns. 10 2073 key 1  

“He © i fos Dakinard + Euorgle bul Sp Che)  
Freestyle Project p | @ Click on New liom ! {| erhe “Buithng projet.  
pene Define buid ppeive usrg Jenkinstie | | © Er ne ad se Fro rc | | mo clean instal i  
utibranch Pipeline oe oe for ©Q Configure swree code eq aitriub repo; | 1 ech Bua completea!  
Folder Grganze ps we fours © Add buid steps ey Dreuute shel)  

Matrix Project Ban tect on muti erernmerds © Soe ad Buia  
Maven Prect Raid Maven based ava rect ,  
Parameterized Joo | Take qu. parameters at runtime Cs JE Rgerds (Nodes)  
Q Plugws | Ans Je ae sepancte maces that ese bud chs  

Ans: ® Plugins exiend the functionaity of deriuns  
- There are 1800+ plying avoidable.  

- Commonly used plugn;.  
Plug Nae E |  
Gat Plugin integrate with 3 veposdonies  

Pipeline Plage ! Create aro rr ppeune ibs |  
Blue Crean + Modern LI for pores  
Poker Plug. {Build and push Docker mages '  
Kobornetes Pugin | Ran jebs m Kubernetes clusters  
Maver Plugin | Bald Maen proeuts  
Erad Bdenscn 1 Sent emat nottbaticns  
Credentials Plugin | ies secure credentials  
Jhvg / ous Pagn | tnt  

0 Toki ve Or C1 Tol |  

- eps to distribute workload and run builas nn parallel  
- Agents can be physcal or virtual machines. or containers  
Docker, hubernetes)  
- Master (Controlies) only manages the jobs ara does nat  
aecute thom (aon alse execute it no agent,  

+g So m Manage duns  
« Nodes  

- Usk in New Node  

i @ tran rane wo andy  
i] Launch agent using  
CO ie INP  
| @ Ga and um amecion  
|  

(Build & Test)  

- me  

Ans [Fabre Tous Ahan Gl © Tal | | Ans + Jo Poe Le Qskatl  
Open Source | Yes Ves Ves Mo (Lonuted) | The oT ei  
Pugs igi Lites Linted Lontted_ pl andifoslsona  
Sof hosed hd to tes Ne © Implemarn buld {riggers £ we push)  
Configuration |UD) Jononsfle TAMIL. TAML YAML ® Add votifications ‘email ¢ Slackt  
Bes br Enterprise oud Prog | Gitta users | Guuck Se . die buds Lo save me  
! ® Reg ean od bulds to save ask poe  


[Back to top](#devops-interview-questions)

---

## 6. Jenkins Pipelines

*Jenkinsfile, declarative vs scripted*

enkinsle, declarative vs scripted)  

Le]  

- (Vet Sis Pr 7)  

- Jenkins Velie 5 a suite of gs that supports  

implementing and wntegrating continuous delivery  

pipelines into Jenkins  

It allows you to define the entwe build, test and  

deploy process as code (Jenkinsfile)  

- Pipeline as (ode makes t easy to version, review  
and maintain the budd process  

0  

Define the C1/CD process wr code  
Belter version control and traveabilily  
Supports complex workflows  
Reusable and mantaable  
Cun run en multiple agents  

s porallel execution and error handling  
Used waely in real-worid DevOps projects  

- [les Liki Fl  

| Comin) || Sr Tie |  
- -F-G) —| ne | 3 for nd  
{See Lode Jenkins Master Agent (Node 3 M ble. anal u  

| ot) (in ein) Ske Hos Fan Pr || | sented 2 tm fle ct go  
! Stems uid Test, Deploy | | Useful for complex. logic |  

oes mode Uh preax  

0 (Jenkinsfile eclrate Pilie  
omeline '[ Octane i {  
agent’ 0 enkrsfie) stage( Checkout} | {enkinsle)  
soges | git hitps-//github coms usar repo. gu  
rage Checkout’) | 1  
steps i staget Budd") {  
"at "hetps /1ygithub.com/userirepo.git’ | \ sh 'myn clean stall  
|  
t li tage! Test’)  
stage Bud’ ( ! et  
sieps | J )  
sh mn rlean watall stage(Depiay ) [  
[a sh "echo “Deploying application  
{Test  
hi i HL Pps succes”  
. ine 5  
rome Extaption ©  
age Depog 1 4 ; echo “Fupeline Faued  ${et  
steps  
sh echo “Depioying appucation _ -  
) ]  
past { [2 "Declarative “pins Scripted Pipeline  
ana | four — *  
echo "Pupelne completed” Sypoax | Simple and structure 5 broowy seeping  
alae | Base of Use | Eas (recommended) Complex  
echo Ppene fuled® | | Fenbidy Limited, {lat sufficents Highly exible  
n t Code Structure | Uses upekne {} Uses noge {1  
a | Custom arding  

"Complex ant stom loge  

Checkout Build Test rr "Sects where the pene rus  
(at Code) {Compe} (skit/ntegrtion) — wo Bir J emaronment Defies emuorment varies |  
_ tos  Spertfes requret tors (IK, Maver etc  
pr aplions . Ppeune lever options {fimeout, etnies. et: )  
— triggers Defines when to rus the opelne ey tid gush) |  
pst Actions after pipeline execation 1success, (ature)  
Examp  

agent an,  
posing Conditional stage execuion  
stage Buia Docker Image }  
a ® (=r)  
sh docker turd - muyapy  

+  
b  
stagei fut to Kequsty 1 |  
sto  
su docket tag myapp usesname  myapp: latest  
se docker rush username/myape uitest  

— codedsout_05  

Keep Jonknshile n your source contol tld  
nse’ declarative pipeline for smpliaity  

se mearwrghul stage names  

se emwronment vanables and credentials  
Add notifcations {Jack 1  

fm  
Use ‘stages “or faster execution  
po sly  

using posi or ty-caton  

.  
- keep the opeune modus and rausable  


[Back to top](#devops-interview-questions)

---

## 7. Docker Fundamentals

*Images, containers, Dockerfile*

- (What is Docker 7)  

Ans:  

(Images, Containers, Dockerfile)  

- Docker s u platform that allows you te package  

an appuction and at sts dependencies mio a  

standardized unit cailed u container.  
- il helps in develope shipping ano  

agplicabions consistantly across different  

environments  

» Docker uses contavierizatwn which is WgRLWEQN:  
and more efficient than traddioras wrlual machines  

pt =3 Dogher Image | Dusker Contre _  

Defindion Read only temoiate ~~ Runung stance of  
, ust to rele containers | un stage  
Yury Sate Stak | Pypamz {rung)  
Purpose Bud and store Execute the application  
docker a a"  

Analogy Blueprint Actual house but  

~ From blueprint  
Bangle | nguc:lmest . Running nginx server  
Lifecycle Created usry Unckerfde Started fram an image  

Ke onents  

Ans: | Lodrfe | Dockerfle 15 a text file {nat convans o set of  
structions to tld a Docker image.  
w lt defines the base u deperulencies, enaronment  
and commands to run the opplization  
rode: 18 "hae nag I  
app CIR vy, |  
[ package. json By aka |  
. opm 1nstall Tote aspen  
6 | rr. due PT  
1 [npn *stari*] + mae one we |  
i  

7] Build and Run a Docker Image  

- @) Create a Tuckerfice (as shown above}  
@ Dit te maxc  

docker bunld 1 myapp:1.0  

@ Ran the contauter  
docker run dp 3000.3000 mane myapp myapp:1 8 |  

@ ‘oz te grin  

he: //localtn 3600  

Dodie  
— Sustem | Shares basi 05 kena  
Resource Usage | .igheweight  
Startup Time Seconds  
Isolation Process level ulation  
Sze Smaller (MBs:  
Performance. Faster  

Virtual Mach (VF) |  
Has its om O05  
[  

Mines  

Fall 05 solation  
Larger iis }  
Slower  

Docker Chent Command line tool wo wnteruct with Locker  

Docker Dapman | Runs the bockgrouna and manages mages  
containers, networks and vouwmes  

Docker Image | Rend urly emoiate to create wontauners  

Docker Contour  

Fuarng estas of an soage  
Docker Hub  

Dockerfile  
Docker Congose  
Volumes  
Networks  

Publ. registry bo store and share mages  
Text “le with structions tz but an mage  
look in define and un mui contr cpobeuons.  
Used for persistent data storage  

Enable romsmurucoron oetwsen containers  

Command  
dix ker version  
dorker pall «mages  
docker images  
douker po  
docker ps a  
“decker ran <image  
docke stop rcontamer  
docker star{ <contairer  
! dooker rm <contamer:  
1 docker rm: <:mager  
docker ula 4 name:  
docker logs <uontaner>  

docker exer at <contamer oh}  

Description  
Jerk Docker ve sions  
Ooweload mage Yom registry  
lst ai mages  
List rune containers  
sh ol comturers (rng toppea)  
fun a new contaver  

Step © contaner  

Start a stopped container  

! Remne o omaner  

| Remove an ymoge  

Buld an image trom Uockertle  
View contamer fogs  

: @ You can run stop. sari. remove ard inspect containers  

- Use gocker ps to see nung communes  

- Use docker emt) fu commands insule a ontaner  
o lotames are coated and Lgklwerght  
a You an mop ports. sel enpronment vorables and mua volumes  

|€B) (Use Casts of Docker  

Ans: e Deveiyeng ad fastng appicatin no tensitent environment  
Muoroservoes arctuecture  
- Continuous Integration ard Continuous Deploument 01/CDY  
Running multiie versions of an appueazon  
* Sunpufying envionment setup for new uevelapers  

- Depoyng applications lo oud patizrms AWS, olf Azam  


[Back to top](#devops-interview-questions)

---

## 8. Docker Advanced

*Volumes, networking, Compose, optimization*

Ans:  

- Volurss are used to persist gata generated  

by and used by Docker containers  
- Data = a contamer ss tot wher. the contamer  

is removed, so we use volures for persistent storage  

o Volumes ure managed by Docker and are the  
reco way to store data  
{Types of Volumes: oo _  
Tipe \ p j  
| Named Voune Managed lay locker fhecommended)  
+ Bind Mount, Maps heat drrectory to contaner  
oAmpfs Mount Stora o memary (temporary)  

(Volumes, Networking, a Simin  

Ans: eo Docker a networking to allow containers ro  

commuritate with each other and with the outside world  
- tach container gets ‘ts own network namespace and IF adaress  
@ locker provides matipie nevwork drivers for differant use cases.  

bridge Deiauil network, soizted network for containers  

host Shares host network namespace (no wsulation)  

none 8 netvorsng  

overiay sed far malti-hoet aerworking {warm Aidbernistes)  
macvian Asagns MAC address 4. contaner  

aston User-defined brusge network |  

# Create a named volute  
|" docker volume create mydata  
# Run a container with a volume  
qocker run dv mydata: appdata Tginix  
# Bind mount (host tr contamer J  
docker run dv (kost/oath:/apo’data nginy  

# List vowmes  
docker volume ls  

- (Toker Come |  

Ans: Docker se 1s a teal to define and run mubu-concainer  
Docker applications using 6 YAM file  
- lt sunplfies managing multiple services. networks and vouemes.  

Lovers 1.8 Useful Commands  
+ sernces  
wo | # stort al serves  
Laage 1ainx: Latest | docker comosse up  
i certs  
“86 89° Start ¢ detached mode  
! vaiumes docker comp d  
hginx cont et /mgimxmgian cont pose up  
depends.ov # Stop services  
- docker compose arm  

1  

image node 18  
comand om stant # view fos  
astumes. dorker ompose Logs  
! agp° ramp  
envi Tanment | # Relald services  
Jk ENv=proguctian tl docker compase up --ould  
oars .  
309-3060"  

{Docker Optimization Techniques )  

Ans: ® Use smalier base mages (Apne)  
- Use mut stage buuds bc reduce mage se | nade. modules  
- Remove winecessary fles ang dependencies. | git  
- Use dockersanore 10 exclads “les *lieg  
- ombne RIN commands bn reduce wgers | Dockerfue  
- se cachuy and eHicient tag strategy dacker compose.yenl  
env  

* Build siege  
“nae: 18 A build  
ap  
package?  
noe sta  

on  

opm rut unig  

# Praguction stage  
* nginecerpae  
tramanuila (app/list Just sshate/nains heal  
8  
{nginx  

“gh. “uaemon oft *  

Example: Create and use a custom network  

docker network create mynstwork  

# Rin two concainers, on the same network  
docker run -d - name aon) network muneteon agin  

Create a wiston network  

doce wun d name apd network mptetwork ngs  

4 Lanter can, COMANCHE using CONAN anes  

curl http //appz  

- [Fi Container Archit )  

| Ans Docker Co Corpse helps nh marage age comrete 2 aolcations wth  
mubiple containers like web’ server. agsbation ard datavase  

. he bibl bb buse mages eq ane! | noge iss Comprisn  

- Remove unnecessary packages Ap  
se docxergacee fle rode axes ob  
Comrie multiple RUN commands. nodedpme  -150 48  
ise mull stage owlds aarxlaes 200%  

- use spect version bags stead of OWS. | nemeapne 30 VB  
- (Clean package manacer cache (eg apt apm} ———  

Ans: ® web amliaton depwoymerd am ven Sever  
. Memsarvaes deveiopment we Node 5 Rinne  
* LC wpees  
- (lates ontauers (HSQL, MongoB. Pstopesig- | er fmf  
- Devioomens anvronment setup .  
- Ruwng agiuatuns ha Mongol Natapase  
Testy and GA environments | posts Poste  
Cloud deployment (AWS GCP Azure) rode | br-Memory Daomcse  
- (Best Practices  
Ans: ke spec versan tags Vast Cammends for Coa  

# Remove asen coruaiers  
Ke mutts stage busids phi  

he environmert varabies to contiqunation docker conteuner prune  
se ect checks » Remove aise mages  

Regaany ardate base wmoges.  

“he oonrvel use om contamers  

oan, ui used mages and aoveainers,  
Js docker compose fur mau concaner 2pps  
Follow least srviiege orale  

# Remove all anused 20%c  
| dock pten pune 0  


[Back to top](#devops-interview-questions)

---

## 9. Kubernetes Fundamentals

*Pods, nodes, clusters, architecture*

[9]  

Ans: “Kubernetes is an open source container orchestration  
Father used to automate the deployment, scaling  
o* pidgin applications.  
. Re os  
scalable ‘and. self-healing way  
- Kuberetes was originally developed by Google  
and. is now mantnuned by the Cloud Native ‘Computing  
Foundation (ONCE).  

A pod is a group of one or more containers  
that share The same nebuork and storage  

- Gontsiners in a pod can communicate with  
each other using localhost  

o Each pod gets its oun IP address,  

= we. “Nodes, Clusters, te) a  

Ans: ley Cops Seallest deployable wit, runs one. or mare containers.  

-   
ANS: o A nade 5 a worker machine in the clcter  
thal. ws pods.  
» can te a physical machine or a WM,  
o Each rade vuns. kubelel, contaner runtime  
leg. somtainerd. or Docker) and uio-prey,  

- Node : Machine (WM or physical) that runs pods.  
- Cluster Group of nodes managed by Kubermetes  

- Control Plans, = Manages the cluster (scheduling, APL etc).  
- Kubelet Runs on each node, ensures contours are running,  

- Kube proxy : Handles networking and service: routing,  

- (Custer)  

Ans: o A cluster is a set of nodes  
managed by Kubermetes  
- It has a control plane and  
ane or more worker nodes.  
- The control plane makes decisions  
and. the nodes run the workisods.  

Yorker Node Work fede Wotar foe  
(Pods) (Pods) (Pods)  

H  
i  
i  
i  
H  
H  
H  
i  
i  
H  
i  
H  

Pod : Runs containers  

ReplicaSet Enos dose ruber f pods ae rnin  
Depioymantt : Manages ReplicaSets and updates.  
Service : ose. pode to te reek  
Canfghtp : Stes configuration doa.  

Secret : Stores sensitive data.  

Manages. exerral access (HTTRIATTPS).  

Bird, Exch pod ges an IP and zon commaicate  
directly  

« Service : Proves a sable IP ard ONS for pods  
Ingress : Manages exteval. traffic (HTIRANTTPS)  

I=  

- (otis of Koen)  

ANS: o Self-heaing and out recovery  
o Scalability (horizontal ond. vertical,  
o Beltar resource utiizatin  
- Rolling updates and rollbacks.  
* Wide econystem ard commuily support  
- Works on mull cloud provers  


[Back to top](#devops-interview-questions)

---

## 10. Kubernetes Advanced

*Deployments, services, ConfigMaps, Secrets*

Io] ee ed  

(Deployments, Services, pia Secretd)  

Why Kubernetes Advanced  

Used tn real-world production envyonments  
Helps manage, scale end secure appiiations  
Prowidss belter control aver configuratiors.  
netwerking and security  

sed to mn modern cloud native and mucroservices  
applications,  

Ans: » [Sees | poas to networx {iniernai or external)  
- Proudes stable IP and DNS name  

- Load busnzes traffic across multiple pls  
» Types ClusterlP, NoePort, LoadSelancer, Headless,  

fe Te | _ Dessnbion  
[I ——  

0  
Ans;  

_ Use Case  

Beau, vse tor  
“nternal tomruscation  

Development testing  

Production cloud)  

" NodePort poses service on each  
' node's IP at g statu port  

{.oadBalancer  

Faposes service tt evtermat  
traffic using doud 18  

Headiess  

antversion 11  
kind: Service  
metadata  

| “name my aon service  
spex  

seloctor  
pp: wy-app  
ports:  
port 86  
Targetfart  

NOE]  

|  
|  
|  
!  
|  
|  
type Clustertp  
|  

Store sensiuve dita ke passwords Lokens keys  
Encoded usin based {rut encrypted by deft)  
Jsed as environment, varubles or mounted us Les  
Helps keep sensitive date separate frm code  

i{ Seeret YAML Exangle |  

{Uses rtm de)  

apiVersion v1  
kind: Serer  
metazara  
name app secre  
type Duacue  
data  
DB_USERNAME 6X11  
08, PASSWORD: bXIyYaN:  

. I 2erc-dowrtime ——  

es o set OE dentical pods  

pv seif healing rolling splat and enilback  

- Manans desred nomber of ri  

o Most my igo ——  

kind Separmens  
metadata  
name my- app  

replicas  

matchiabess  
2p. wy-app  
template  
metadata  
Labels  
app wy-app  
svec  
centainers  
name myn  
mage nghns latest  
ports  

Ans: » [Confers non sensitive contiguratim data  
o Helps separate configuration from appcation code  
(an be used as environment. vanarles or mounted os flies  
o Useful for different environments (dev. staging, prod)  

Eryn  

apwversion wi  
Kind (cnfighap  

metadata, Confighap  
name app: config  

data =  
APP ENV. proauction® ood  
Db_WOST. “mysql” .  
DR FORT. 3306" {Uses configuration}  

Pod YAM. Example  

apiversion: v1  
ina. Pog  
vet adata  
name my  
spec  
containers  
name app  
wage nglax lates  
env  
nama APP_ENV  
valueFrom  
. configMapkeyRef  
name. aph-config  
key: APP_ENV  
nape DB_PASSWORD  
| . valuekrom  
secretkeyRef:  
name apD- secret  
key. DIB_FASSWORD  

ape  

» Grudually replaces ad pods with new ones Ans: © Sate mer of replis Ans: o Use mecrungiui rams ne bes  
- If 1ssue occurs we can relfburk fo previous version marsially ow aabomaicaly * Separate Lorf.qMups ana Secrets  
- Helps hardie increased soe tor configamntion and sensitive datz  
ii Useful Commands i ers EEE— ® ise rolling updates for cere dwndme  
, \ Commands ® en resauce lunts and requests  
| kapertl se’ mage tepliumenr my ary apn EA ! I oe mmesnaces for belle  
| . A . ious mage kubecth sa demNMENL Ty a0 o ose RBA for ac Pll oat  
Kuheri] ntfs Ji u ” hms 3 =o  
| ahertl coffont status deetoument; my acy 0 deo stimu Tepucas= . Reguarly wate. ard motor  
| kupert) wwilow arc depleymenz- ny atk» rmiback wubeell get poas your applcaiions  


[Back to top](#devops-interview-questions)

---

## 11. AWS + Cloud Computing

*EC2, S3, IAM, VPC, cloud services*

- (What = Cloud Computing 7)  

Ans:  

Cloud computing provides on-demand access to  
computing ~esources (servers, sterage. databases.  
nebwerking, etc" over the internet  

We can use resources without owning physical hardware  
Helps n scaling, cost optimization and high ovailublity  
Mor providers AWS, Microsoft Azure, Google Cloud.  

Proves vertu servers, storage, networking  

1a5 eg Ez VPC, 53)  
Pas Frovaes platform Lo bud wd. deply pplcaions  
| feg Elastic Beurstaikt I  
| Saas Prowdes rena; ta use software over miervet  

| feg Grail Salesforce)  

"(EC2, S3, IAM, VPC, Cloud Servi  

- (AS Cabal Tnfrasiruchure )  

Ans: eo AWS hos mutiple regions around the world  
- Each regon has multiple Avaiandily Zones (AZ  
- Helps un high avaiiability and disaster recovery  

Region  
(eg ap-south-1)  

A2  
(Data Center)  

AZ3  
{Poza Center)  

(Aaa FC2 (Bac Compl Co)  

Provides scatoble virtual servers mn the cloud  

We con lounch, stop start, and termingte mstances  
Different wnstance types for different use cases  

Used tn run opplications web servers, databases. etc  

General Purpose (12, 3)  

Compute Optunuzed (c5)  
Memory Optimized (15)  

Storage Uptmazed (3)  

Heios Lo manage users. groups. rules and permissions  
n AWS  
Controis who can access which AWS resources  

o Follows the principe of least, privilege  
—-. Ea ® Usen to depley secure and scaiable applications  

- (nuzon 53 (Single Storage Server)  

Ans: ® Provides scalable and durable object storage  
- Used to store files. backups, static website content,  
logs datasets, ele  
, ® Hghty awdable and secwe  
- Supports storage classes for cost optumezation  

Proves an wsclated virtual network in AWS cloud  

. to central IP address ranges. subrets. routing  
secarity  

- We car create publi. and private subnets  

Description  

* Conte Delvery Newer (CON)  
DNS serve for doman “outing  

' Tan am  
Elastic Lood Balancer: Disriunes taffic across multiple stances  

, Block storage ‘or CZ stances  

SES antirer orchestration services  

DyrancDf "Nod actabase (uly managed;  

Serene: amps rr te iba. ange sees) |  

- Host a was application using CZ and RUS  
- Store stake website fies n 93  

- Use CloudFront for faster content delivery  

- Use AM far secure access control  

- Depioy appluations m a VPC with publi and private subnets.  
ole Auto Scaurg for banding traffic seukes  

- (Best Practices  
Ans:  

Fao oust proviege assess 1 1AM  
Use mutes Availaptacy Zones for tuch averdabisiy  
Enadte monitoring with Cloudwazch  

Uke $2 lifecycle poucies for cost cptmazation  

Keep senstive data encrypted  

Tag rescauces foo better management  

- Reqularly review and ean wssed resourzes.  


[Back to top](#devops-interview-questions)

---

## 12. Infrastructure as Code

*Terraform, state, providers, modules*

Ans: e infrastructure os Code (JaC) means managing  
infrastructure using code instead of manual steps.  

- We define resources (servers, networks, databases, etc.)  

- I helps in consistency, version control, automation  
and ibility,  
o Popular Ia tools: Termaform, AWS CloudFormation,  

~(Terraform, State, “Providers, Modules) -  

- (5: Torin  

Ans: eo Open source and cloud-ognostic (works with AWS, Ame,  
GCP and many more).  
« Uses declarative configuration tanguage (HCL).  
- Maintains state to track real infrastructure.  
« Supports mochiar and reusable code.  
- Helps in automation, collaboration and infrastructure  

{  

region = “ap-south-1°  

resource “aws_instance” “web”  

= ane cumeode 1234567890"  

| SSS  

- (Torso 5a)  

As: ce Torti ops track of rl scr wing a soe fle  
(terraform.tfstate  

oe stam yar confusion ond, wa ers  
- Helps Terraform know what is created, updated or deleted  
Foner Xeud ae  
bockend (eg, 53, Azurs Storage) wih ste  

fe, , has Sage king (e.9. DypaeD)  

ani  
instance_type = “t2.micro"  
tags = {  
Name = "my-server®  
}  
EE  
(7)  
Ans: « Providers are plugins that allow Tesraform bo interact  
with cloud fatforms ard other tools o Amodie is a cation of 4F Fles in  doctary.  
- Exongles: AWS, Azure, Google Cloud, Kubernetes, Docker, etc. © We can use modules front local folders, Git repositories or  
- We specify the required provider and version in our code. Terraform Registry,  
o Modules make the code cle, scalable and reusable  
I" comratom ¢ {| {Vodde Structure] | {Unga Modie] |  
| required_providers { Pt i  
f aws = wy-module/ + | module “vee! { i  
source = “hashicorp/aws" spain. tf ] | source = = "./modules/vpc" |  
version = "~>"5.6" variables Af {1 cide = "10.0.6.6/167 i  
} outputs. tf ! | i !  
I —— 0 J CO J  

: pr errer SRT  
o Use modes for reusabliy  

» Define clear naning comentions and fags.  

- Keep sensitive data in variobles or environment variables  

- Use separate enviroments {dev, staging, prod).  
- Review and we beraform plan before aly  

- Keep the cade in version control (Git).  
@ Regularly cleon up wused resources.  


[Back to top](#devops-interview-questions)

---

## 13. Ansible + Configuration Management

*Playbooks, inventory, roles*

. Ancll s 1s on open-source automation toot used for  
configuration management upplicatuon deployment.  
ard orchestration  

- It uses sumple YAML praybooks and follows an  
agentless architecture {nc software wistallaton  
required on target servers)  

- lt connects over SSH (Lirw/Unu) or WinRM (Windows)  

- Popular for its smplicity, readability and wiempotent  
automation.  

(Playbooks, Tventory, Roles)  

| © CH Us Anti 7)  

- Agertless (no extra software on target mackines)  

Simple and easy to leam (YAML syntay)  

Idempstent can run multiple tunes safely)  

Pov for configuration management and. deployment  
Lerge rommity ind many pre-built modides  

Car: manage malbiple servers in  

Usefui for infrastructure automation, patoning, provisictsng.  
ard azplication depwymest  

- Ansigle is installea nere  
. & Furs plngpocks and moddles  

- (sbi Fic  
Ans: eo Moduies are reusable wuts ot code that perform specific tasks  
on remate servers  
- Ansibie has many built-in modules for package management.  
file re, service ravagemt, el  
. BE a  
str ad hoc comm commands  

Migr va $57 o Wek  

aeleow 05  

ww wnstallation requured  

O (Tvetory )  

Ans: Trwemony file coma the st of servers (hosts)  
» We con define vidual hosts, groups and variables  
» Default iwentory file location. /etc/ansible/hosts  
» We cn also create a custom inventory Fle  

| Livendory Fle Example (hosts) |  

[webservers]  
web? ansible_host=192.168.1.18  
web? ansible host=192.168.1.11  

(dbservers)  

dbl ansible nust=192 168 ) 20  

|ali vars;  

ansible_user-ubunty  
ansibie_ssh_private key file=-‘ ssh/id_rsa  

J ——  

O (Pods)  

Ans: o Plagbooks are YAML files that define 2 set of tasks to  
be executed on man nodes  

@ They we decloratve easy te understand ard verswn  
controfluble  

- A plaghock contains oie or more plays. each with a lst  
of tasks.  

fle Create, delete, set proms:  

a ay  
Useful for large ord compiex projects  
- Roles make oode reusable, mechiar and maintanbie  

nave. Deploy Web Server |  

i hosts webservers |  
become ves |  
|  

|  

|  

templates/  
filess  
vares  
nan  
defattal  
main yn  

i roles:  
‘ wy- role  

uame: Install ano start Ngim.  
hosts webservers  
become yes  
tasks  
ame  
apt:  
name nginx  
state present  
- mame: Start and emable Nginx service  
service:  
name. nginx  
state: started  
enabled ves  

Install Nginx package  

|  
|  
|  
|  
|  
|  
|  
|  
'  
{  

{hse meaningful inventory names and groups  
tse roles for betler organceatuon  

Keep playbocks ulempotent and reusarte.  

Sore sensitive data using Ansible Mont.  

se varabls for erroomert-ecii. configuration,  
Test playpocks tn dev/ staging before production  
Regularty update Ansible ond roles  

[Back to top](#devops-interview-questions)

---

## 14. Monitoring + Logging

*Prometheus, Grafana, ELK, alerts*

(Prometheus, Grafana, ELK, Alerts)  

- (What is Montorig ond Logging?) 24 (Why is & Inportant 7)  
Ans: » Monitoring is the process of coitecting snd visuabizing Helps detect issues before users are affe:ted  
metrics, and healih ants from systems. agpicaticns Proves real-time visibikty to system heath  
rastrc Useful for trouieshooting and root cause analysis  
+ Losgmg is the process of cling, do . 9 onc” a  
oh logs Go debug ‘ses toring od stem heips mantau. aptime. avadabliey and performance  
bender Supports capacity plang and scaling decisions  
- Heaps in relaplity. performance op Mert Leams aboul critica issues automaticusiy  
incident ressiutcn and proactive arti Essential for modern ctoud-nalive ana misroser ices  
Logstash, Kibana), Aartmanager applications  

- DPepulor toois. Prometheus. Grafana, i {Bwsticsearcn,  
- (Monttoring Architecture (Prometheus + Grafs)  

wnzaticn, fuster  

£  

Prometheus  
(Coliacts & Stores  
Metrics) ®@ Prometheus scrapes meteics a regalo utesvals  

: 1  
(D) Applications expose meircs on /metrics |  
oT rp p—  

|  

Kbona | (3) Logs are coleced From appucations and servers |  
@) Lugslash parses. Fillers and sends gs to Elasticsearen,  
§ 3) Blasticsearch shores and inferes tops  

‘® Kibana 15 used to search an wsualze ings  
ith dashboards.  

Loe itu  

. Cima Ans: ® Grafara is used to wsuauze metrics, logs and traces  

- Nt coltects metus using a pull model {scraping . rts data sources (Prometheus Elasticsearch  
= Ses me senas data de om database Cpe ery 4  
- Supoarts service discovery, alerting and Alene queres (Proml) © Prodes nteractive dostbowrds ana cients  
a » Hols in better anersinding of yen peciomace  
|promethes yl Eagle) | pondhalgt | ore  
global  

| Grafana Features  
- Dastbeards (graphs, parels. vanables)  
- Aertryg {based on metre thveshotds)  
- Mille dota source support  

scrape_interval 15s  

scrape configs  
job, name *noce  
static_configs  
targets |“localnost:9100 |  
300_name app’  
state contigs’  

- i © (Conn Vii ol Lr)  

Ans: » Alertnaroger vandles oierts sent ty Prometheus AS: | Conn Via | Tomas]  
- con send dint bo Emad. Sox Pager, Webeet. ec (Comen Welis | | T Common Logs]  
- beios n deauntcaun group ard routing of alerts [Metric | Description Log Tips a Description  

Syden  

route  
receiver toam-alerts  
group by: ( alertname | |  
recetvers  
name “tess -aserts  
email configs  
- to) "tessgexampie, cor  
sublect: "Prometheus Auec: 11 Srouosbels alertnate |  

ctor ey metrics (CFI) memory, dis application) metrics) .  
Set meanagfal alerts with proper thresh: .  
- lise dashboards for better visualization -  
» (entrouze a using ELK stax .  
- Retain logs for on aporar ate period .  

Use structures n  

hk a nd Le ble Sg  
eo rks  
Monto wfrastrusture applicctions and business metrics  
Regular review and tune alerts to reduce nose  
Enswre hugh avadonilty for montormg and loggrg slack  

[Back to top](#devops-interview-questions)

---

## 15. Networking + Security

*DNS, HTTP, TLS, firewalls, SSH*

(DNS, HTTP, SSL, Firewalls, SSH)  

O (wei ing 7 4 (Why is & Important 7)  
Ans: eo Computer networking i the process of comectung Helps m understanding how applications commucate.  
devices to share aaa axd resources over @ network ip ;  
- It enables commanication between clients, servers  
und other devices pay standard p protocols.  
o Heps n buldrg dinrbuted ster. oud cpplsatons  

.  
- Useful for troubleshonting issues ‘latency, tmenids ele.  
Important for security (Rrewalls, encryphion azcess contrcl)  
Required for designing scalable and reliable systems  

- Used in ciel, Devdps, mucraservices and distitbuted. systems.  

miceoservces  
o Uni reer is essential for DevDps,  
- (0X5 Donsin fons Sten) © (TP 7 Fis  
Ans: Los Done Ne Soe | Ans: © HTTP is a protocch used to transfer dala between  
into IP addresses a dient wid server  
- IL works like a distributed database ® HITPS 1s a secure version of HTTP ung SSL/ ILS  
- Helps users access websites using names wisteod of IPs eneryphion  

- HITS encryps date. ensuring confioertiality oud muegnty  
- Commen methods: GET, POST PUT DELETE, PATCH.  

0  
! 404 "Not Found  
500  

odadscul 05 me ———  
o (6)  
Ans: ® SL 5 Sears Sa Sockets Layer) and TLS (Transport Layer Seaurity) | Ans: @ A firewall monitors and controls incoming ard extqoen  
provide encryption for data on transit network toaffu based on security rules  
« They ensure corfidentiskity. integrity and authentcauon » Helps to block mauthored access and provect terme  
« Used in HTTPS, socioe ama and ster secre prtocals networks  
- Ei —- ® Can be hardware based or softwere based  
. SSL/TLS Handshake (Simplified) | o © Used to allow or deny traffic bused on IF addresses  
a Saver © | ports, protocols, et  
{Pre Waki 1 '  
Helo (Sect rl St rm tanpenng : !  
prem o Ahertiates rer || Icomng — [| [| |  
3 isthatebows (ued cunt aptanaiy) | Traffic Internal Network |  
| Firewalls Seer / Mpa |  
ET r— p— | Alowsa te port 80. 3451 |  
4 Blucved {eq port 22 from unsnanen IF) |  

Ans: = resrn  

o It encrypts the communication. between dient, and server  

- Commonly used for server admestranen and fle transfer  
(SCP,  

- Uses pubiic ey and pewate key authentication  

1  

Desenzon  
hme res lo ery os bn eb  

farts 3 pec revs 8  
7 Sete cies for commun (TTY CP, OF, ec)  

Fela connteton. nena protest  

Ed]  

. Sporty Bs Pres strong Bel Palin and 55H key wtheniuation  
- Enahis firewalls and restr unecessary ports  

- Use HTTPS and valid SSL/TLS certificates  

- Kesp systems and packages updated  
.  
.  

| Check SLATS carvcicates  
| Secure remote access  
| Check oper. ports and connections  

Feilow priscple of least. provlsae  

Lorde Frew rules  
Mont and fog nerwark traff  

Gare and wraiype netwent puckens  


[Back to top](#devops-interview-questions)

---

## 16. DevSecOps + Pipeline Security

*Secrets, vulnerability scanning, RBAC*

- DevSecOps means integrating security ito every  

stage of the DevOps Wecycle  
Security 1s not a serarate steg, it 1s part of  
developmestt, C1/CD pipeline and operations.  
Helps a budding seawe, reliable: snd compliant applications  
Defects and fires securily sues early in the ppelie  
Foliows the ind of en Left Sry  

- (i  
Ans:  

(Secrets, Vulnerability eT RBAC)  

a issues are caught early, reauring risk and cost  
Prevents sensitwe data leaks |secrets keys tokens,  
Improves application and afrastructure security  

Helzs on meskng complicnce reqrements (GDR. HPA etc.  
Pentects against attacks and vulerablites w prodactior.  
Bulds 0 securty fos culture m development feams  

- Secrets are sensiwe normazion ke AP ka,  
passwords tokens ana certificates  

- Shouid never be hardcoded n code or stored in plan tex  

- Use dedcated bacls Whe AWS Secreis Manager Vkashd.orp Vu  
our Kubemetes Secrets  

- Rotate secrets bj and use wast prviege access  

Keep secrets pss ret and most  

aptversion- v1 f  
kid Secret i  
netadata |  
name apn secret i  
type Opague  

data |  

DB_PASSWORD  bXLyYXNzd29yZA== # ousend encoged  

sdedsd BE  

- Helps ta detect, Jo winerabdties wn code 65,  
ertarers od rasihire pen  

- Tpes, SAST DAST Dependency Secnung, Container Scamung  

o Should be tegrated w UD pyelne  

- Popular tools SonarQube, Try Seu, SWAP ZAF Car  

- Helps to manta secure and up-to-date sustems  

| nigra dod i i  

| frastructire 5 Suan  

Tige “What it. checks  

FST tt pk Sart | Soe os ty wn |  
eva rn ie  
: Deperdency Scarring Trea party lioreres and peosages |  
| Carbaser Scnang gm sian sete  
|  

@ (EK Ro Based Ares Cri)  

Ans: © RBAC ontrals who can access auch resources  

- Asses permusaons ised on roles ‘eg admin, developer viewer  
- fps on following the frucpie of least provime  

- Used in loots (ike Kabermetos. AWS TAM. Gntthib abe.  

- Prevels unuthorued acres and reduces security rk  

sonny | DAST (WES 747!  
!  

Soarube | Lok gay wa 457 Eu  

Sk  Depenionsy ant crvane wong” nena Seaneing  

Ty Coon ma bem) hleiaty Scoring  

OMS IP TOA fr wr gn | OUST  

Pasha Volt rm 1 sees Monageoen  
[ere—  
| Ree sty  

Example (Kubernates Kiderrales BAD) | (Cag) |  
I ewversion roa a Thac acthorization.kds waivi |  
[ ani: fale |  
l} metadata |  
| name developer |  
| rules |  
| apiGroups 107) !  
| Tesuaes [pon services | |  
| weds loger’ list’ “create “pate !  

‘delete’!  

@ EEG)  
Ans:  

- Now zor sees ais repsiors  

. Sr i cous or web  

Ue automasad sinersbildyy soarvuny  
[Ws] Te  

Enable SBAC ng flow tent rome Woop sos te aa  
fd ® Scan conzaner mages verore  

- keep teoendercies 3d cnt deplcpmert  
ages wpted ® lo BAC for Kabereeres cusens  

* Us sonal commits and branch ® Detect winerabxl bes x  
proteczion depencencies  

- Most and alert on sect events ® Mra ad det m sry  

- Ieeyate sens tote mn every cee sweats  

- Regan cul aces ane perms. Comply wth ndusty samy  

stardaras  

[Back to top](#devops-interview-questions)

---

## 17. Deployment Strategies

*Rolling, blue-green, canary, rollback*

Cling, “Blue-Green, Coy Rollback)  
| © (Wi ore they Tnporkant 7)  

= Ong dag we frst wa ole Ans: » Minimize downtime andl service dis  

Reduce risk by gradually releasing  

Alo suck lle oh gs rr.  
Improve user experience and system  

Enable testing in produttion. with real user fraffic.  
Useful for large scale and high availobility systems.  

release  
- Used to deliver new features, bug fixes ond  
\ fms praanats o ¢ irl mar  
rollback in cose of issues.  

Ans: » New version is deployed gradually by replacing  
anor te 4 re.  

seeee  

remains available.  

- Two identical environments: Blue (current) and  
Green (new).  

- New version is deployed to the green environment  

» Traffic is switched from bhae to green ofter testing,  

- I any issue oocurs, traffic can be swikched back  

After Deployment  

“ J ——  

to blue instantly  
Blue Environment. Grean Environment.  
(de - v0) (the 12)  
UU AY EEE RET erg — = = = = mm mr mmm ———y  
== I  
Ans: @ New version is released to o small percentage i  
of users fist erase :  
o IF sengling works fie. is rualy old | tuff bo Version 2 |  
aut to more users. me i  
- Helps in detecting issues with real user traffic. |  

4 90% traff 10% braffi O% traffi 100% bef  
- Reduces risk by limiting the blast rodias. afl ~~ pi Ie  

{  

Ans:  

- Rollback is used to quickly revert to a previous  
stable version if the new ment foils.  

. Con be done manly or  

(using health checks}.  
- Essential, for maintaining high availability.  
Works with all deployment strategies.  


[Back to top](#devops-interview-questions)

---

## 18. Troubleshooting + Real Scenarios

*Production failures, debugging, recovery*

- (What is Troubleshooting 7)  

(Production “Faihures, pois fee) Recovery) j  

Ans! e Troubleshooting 1s the process of identifying . [Bus § bet 7 to reduce downtime and business impact  
analyzing and resolving tssues wn systems ® Improves system relbility and user experience  
applications or wdrastructure © Useful for handling real world incuents  

- 1 helps to quokiy find the root cause and © Bulds problem solving and debugging skis  
restore normal oparaticns o Helps ‘ uk recov and bette Gecinon  
In production, tt is o crtbcal skill for DevOps, on "y  
on it roots Essential for managing complex distributed systems  
- I unolves using logs monutortng, tracing and production  
systematic debugging steps  
- (Tooubleshooting Workflow  
TC | 1 Henify 2 Analyze 3 Find Root Cause 4 Fu 5 Verify 6 Prevent  
Detect. the issue Check logs, Narrow down Apply the fx or | | Confirm the sone Implement  
ad ir intial melrics and the exact cause workaround ws reschved mprovemers ta  
informabion system state avoid recurrence  

vr  
Figh Memory Usage ener large cache, wvlosed zonnectons  

Applection Dvn! Crash misconfquration, vesuarce mats  
Sow Response Time High bannato sues. noberk sues  
Yugp Error Rate + Cade buy aependency fadure bea desiogments  

lar tos, oi fis. cute, dia goth  
tab Corvin Fal, 06 sve down, neh se, ox avn  

Cobre Goboor ~~ Alaalon mr, wong anf, sang sores  
High Network Latency Network congestion. DNS issue cross requon waffic  

«caetsou_(F  

Logs help bo understand what hazpened before,  

dung and after ar issue  

Check application Logs, system los and. container logs  
Use toois like grep Los, tad, ELK, Graam. Cloudalch  
Look for error messages stack traces and warnings  
Corate lgs wit Umslanps and rtrcs  

2026-10-12 12:45.23 ERROR [UserService] Failed to  
connect to database Connection timed out |  

2026-18-12 12 45 24 INEM Retrying comnectior  
2026-10-12 12°35 25 INFO  

|  
|  
|  

Zenoect jon estabilisned |  

top / top Chek OU ard memory uscge  
& -h | Cheek dk space  

free Check memery usage  

ps ox I Lut running processes  

netstat -tuin | Check oper. ports  

ss dun : “Mogern alfernabive to nefstat  

curl Test APL or service connectivity  

ping Check network comnectuvily  
wok + dg ON Loop  
bec get poss | Cheek Kabermeles ood status  
hubect] logs <pod> New pod logs  

purnaiet] u <servce> | View service logs (Loni  

tol + <ogfiler Real time log mntorg  

Vubernetes pod | Pd restarting Agpixcction eer Chek pod bogs  
cra loop ogoin ad ogan_ 0d «arty fix ofan  
poe [mCi Gotu ee  
Disk space ll | No space Leh ep) Go i  
Memory {eck torn fo ce cr re  

- (hooey Sis  
Aes:  

O (if Pui)  

Anse Aways monitor key metres wd logs  

[oJ  

- Sesto the affected serve or contaner © fromethers + Ganiana (Motoring!  

o Rollback to previous stable version © Sd up lets for crea sss © HF Sack (ag)  

- tke health checks and auto recovery, @ Use structured bggrg ond prope log levels ® Detodog / New Relic {Dbservabiizy)  

- Scale resources of asesel © Keep vuniocks for common scudents © AS oadwetch Legs ond Meincs)  

- Falover to backup or scomaary regon © Practoe troubleshoot) i staging emeornert. ® lubecti (Rhuvemetes debug)  

- Restore from backups for dota sues ® Docurerd rodents and team from them ® Sentry (Emo tracking]  

- Comruncate with team and user ® Autoreote recovery where possible © Jeger (Distrputen racing)  
about the stotus ® follow post irsucent review process ® PogerDuty (Alerting)  

[Back to top](#devops-interview-questions)

---

## 19. GitOps + Modern DevOps Tools

*Argo CD, Helm, GitHub Actions*

- (hat is Gils 7)  

Ans: GitOps 1s a way to manage infrastructure and  
application alan wing GL 0 the srl  

source of tru  

Desired state (confi wa) (5 stored nn a Git  
Changes are automatically to the cluster  
using tools be Argo CD.  

Follows the principles of infrastructure as Code and  
continuous delivery  

GitOps + Modern DevOps Tools |  
{Argo CD, Helm, GitHub Actions)  

Prowdes version control, audit trad. and easy callbook  

- (Fu ie Fi 7)  

pros pm relability and consistency  
Provides version histcry and auddt fogs  
Enables automatic and safe deployments  
Reduces manual enterventicn and human errors  
Supports rollbacks and disaster recovery  
Helps maintain the deswed state n production.  

.  
.  
.  
.  
.  
.  
- Works well for microservices and age scaze systems  

reir  

£2  
elif | |e wd |  

Yo) (GitOps Tool)  
Argo CD is a confrnuous delivery tool for Kubernetes.  
1% watches the Gil repository for changes  

Automatically ses the desired state to the cluster.  
Proves a web Ul to mondor ard manage deployments  

rg  

Automatic sad manual gw  
Drift. detection  

@ Rollback fo previous versions  
uli duster suport  

Web Ub and LLY  

Supports rollbacks, multi-cluster and multi-envirorrent. setups  

teat wih: GUGHAL. Glial Blhuke)  

EE  

aprversion  
kind: apolication  
wetatita  

nase my-azp  

spec.  
protct. devautt  
source  
epi © DEeps //gittun om username’ spp. git  
targetaents)  
antl  
sestinatior  
server Fitpr:/rkubernetes datmall sur  

natmgqace ty: adp '  
svncPalley |  
automated  

prime true  
selfieal: true  

- Heim helps to <a dg on configure and deol copications |  
a Kupemetes usu charts.  

- Charts are le ferolates with <onfiouunls values  

- Makes it easy to manage comple appications  

* Supports versonung, rothack and dependency maragement  

. Rol rt to rons roc | | heim  

CT  

* helm add Ietnam: Hos charts bitname comb  
ain en rao st pn  

Youues gon Cofiration fie " helm snstall map bine: ngrs  
1 ® Refense tare of 0 ort pel Lik  
te Helm Repo Stores charts ela, a nyopp Fi  

rom i  

- (Gittib Adions T/D Aomation) |  

Ans: o GitHub Actions 1s used to cutomate {LCD workflows  
- 1 runs workflows on code push pull request or schedue  
- Can be used to build test and deploy ap  

- Supports multiple environments and secre: management.  
o Works well with kubernetes, Heim and Arge ID  

name Rr to Kubernetes  
on:  

branches | wan |  
10bs.  
eplos  

0 (Endfo-End CUED Flow with Git0ps )  

rem-on  abmitu- latest  

- name (heckeut coo  
uses artions/ehecko tes  

Doniper | Gat Actions | {unde Monies | [ge  
Push cade to Te n  
|| re le | [Pr  

awe. Set up Kubernetes CLT  
azuressetup-kibsei Hd  
Deploy using ein  

uses  

name  

nm: |  
hein uograge --  

tev |  
|  
|  

star] my-ape chart vf  
~create namespace |  

~-namespice sy apn  

Ans; o Use Gb as the ange source of tndh.  

Kop manfusts and Heim charts erson controlled  

Use automated snc with Argo (0  

Implement proper access ambrol ond RBAC  

Use itty Actions for culated testing and.  
Store senstve eoemation, wi ntHub Secrets  

Use separate envrerments (dav stag prod)  
Monroe devioyments ane at 2 alezs  

.  
.  
.  
.  
.  
.  
»  

- Chis)  

Ans: Deplogng mcrossrwans appkeatons  

Used by compares Lie Netfin Atri Shey  
and nay cchers  

Ans: » Mp C0 (Ri0psT - Mtps:iaryo-od recithedocs so  

Wrap rene dpe o Hin htonnd,  
face hing rae naps © Goth Acts https “docs thud comsactons  
wolag bus ied bps, PR TRE —  
tana : © Helm Chars - hos Harnfictbub  
.  

Ab Formers Mam Hi. ub cure pers  

[Back to top](#devops-interview-questions)

---

## 20. Real-World Scenarios + Final Revision

*Practical questions, command cheat sheet*

- (ul i Rll Sxiri 7)  

Ans: ® Real-world scenarws are practical problems faced  
production. emaronments  
- They hip us apply Devlps concepts to save ackun issues  

@ Buiids problem salving skills and prepares for terviews  

Ans:  

Poge 1  

(Practical Questions, Command Cheat  Shest)  

Hops wirsnirg how glare bose nl  
Improves debugarng wid decision making skulls.  
Prepares you for production incidents and. interviews  

Buisds confidence to handle comptes sues  
dseful for SRE Devlps and clo res  

.  
.  
.  
- Teaches yu to work under pressure  
.  
.  
.  

wd ose tasks Helps ot quek recovery an. mune dowetans  
- (Connon Red Word Scorn © Cexwrio Fromgle: Appliccion Dow |  

Ans: T Decrgtn Ans: (Te Vb | i ca  

Ap bk ctl fr sams  @ ut ber err Hl syotemctl status J  

Ws ansaty bt | @) Ou aon wis t pal + erm  

Hep Manory ge Serer meme fl i | @ ce wr ss fare |  

Daa Mot Ropar 06 coach ful ow ers | | | @) urs ere a (0 Meum, 08 || fee i  

| Dk Spaue Ful Di usage reed 100 perent , | @ tm stn cov I] docke us |  

| Contaner Crahlang ~~ Kubereas  bops restarting [- Z-—— bh  

Depayrent Falire New versan fs to copy | © tt tr wer cam | ie i  

Serve NE Reachie Nebr r ONS sue i |  

Fgh bogus Tow Applian sow ) | |  

Sut loidod ©” Unathoed sees or msacons aly |  

Lop Wot halcble Las msg ot gelling costed | | ;  

0  

- Orex (6 usp ama uv orocesser he  
Fy I  
- lent? the process consuming CPU |=, arte | hd  
- Meck orpucation wg | stat  
- Hie recent cranes or deploymerts!| gone ctons  
wubect! top pons  

@ Otinze axe or comhrchon i  
@ bat we rand hubectl descnbe pod came»  

\, lubectl get pods  

|  
,. tubett describe pod wanes |  

| @ Cot ri  
| @ te mm tc, bert] logs 00> prov  

- vet es iis pt gt os |  
| @ Fx the ome ara redepay avect] ollnt a |  
1 QD ie rons org srs cosin. dplogrens rane: |  

[Jee  

(a pe  
€) Chest disk » dh  
4 =r du sh * sort «h  

@ ions large fies ant erections  
lous lis temporary Fles and unset aclu  
@ ew og retain  

@ Inorvose dish sae if requred  

| fied + type t sue $100M  
eumatetl —-vosmm  
Hocker system prune u  
[a —  

- mea |  

|  
|  

1  

- Comite Boma]  

Ast (St i ry  
\ @ Dhak deroyment status fuect] get aspioynent  
@ (neck pod is wl owls fuvect] describe deoyrent name>  
derby the fede reason pect! ios o>  

Quin fect] get events  
1) Rokock to preva versan f named | ml kat nay dnp me.  
"© Test in staging before rsagpoyny |, KOT TH 00 ha  

om thls om a desoroe ewes!  
Cn gy a |  

—  

Understand all 20 tonics Horougly  
Practice anportant commands  
Sobve ren werld scenanos  

‘ry hangs on lads ard projects  
Make your own shart notes  

Ress key concent ed diagrams  
Practice aterview questions  

Go trough common sues ana ¢ es  
Keep a cheatsnerd Fr quck resin  
! Practue 1 a stagng envionment  
n [3 Be ready to +sian 11 npr warts  
Oto soma war intest 200s ant res  

Getlit ); (FY Common Interview Questions  
Ans: 1 tow & gu Srabirsiost a odcion se”  

2 Wha 4p 0 gu. lw wer cic  

3 for do gn ir heen process 4 ag nf  
& wu & os condi 0 ine deiawers ”  

5 How © go iba 0 Kibemaies depoymers  
6 wit too & gu 2 Pr 0g mass”  

7 Mou db ypu monage dk pas ©  

8 Wid 5 or ®orod to urls recon,  
9 How do uo: err meumm sowtore *  
10 Expr pix weconng ond arty state  
1 Whah som & gu se do deegang  
12 dow & go rar T oven RGAE  


[Back to top](#devops-interview-questions)

---

