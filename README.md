# Hi, I'm Daulton Truett

I'm a software engineer in the Dayton, Ohio area focused on **systems and backend development** — C/C++ and Python on Linux, virtualization, concurrency, and the services that run on top of them. I'm currently completing an **MS in Computer Science (Computing Systems)** at Georgia Tech, after a BS in Computer Science from Southern New Hampshire University.

My background is a little unusual: I also work as a **paramedic**, which is where my biggest shipped project came from. I like building software for problems I've actually stood in front of.

I'm especially interested in **defense and aerospace software engineering**, and I'm looking for junior / early-career roles in systems, backend, full-stack, or software testing — Dayton local/hybrid preferred, Columbus/Cincinnati commute OK, remote welcome. U.S. citizen, eligible for the security clearance process.

## Featured work

### Systems projects (Georgia Tech MSCS)
*Course project source is private per the Georgia Tech Honor Code — I'm glad to discuss the design in an interview.*

- **Virtualization Resource Manager** — C, Linux, libvirt, KVM/QEMU. Dynamically balances CPU load across virtual machines by adjusting vCPU-to-physical-CPU affinity based on observed utilization, and redistributes memory between guests via ballooning while enforcing minimum free-memory thresholds. The core challenge was feedback control: acting on real, persistent imbalance without oscillating on noise.
- **Shared-Memory File Transfer** — C, Linux, POSIX shared memory, semaphores, pthreads, message queues. A client-server application that moves file data between processes through shared memory, with requests on a separate message-queue channel and semaphore-synchronized producer-consumer buffers guaranteeing data integrity under concurrent access.

### [ParaStudy](https://github.com/DaultonTruett/ParaStudy) — live at [parastudy.us](https://parastudy.us)
A full-stack study platform that helps paramedics and other healthcare providers master emergency medications: a public medication reference, personal flashcard decks, and quizzes with saved results. Angular/TypeScript front end, Node/Express API, MongoDB, JWT authentication with automated password recovery, and an admin interface for content management. Deployed on AWS EC2 behind Nginx and Cloudflare. Built from my own experience studying for the job I now do.

### [Disease_Diagnosis](https://github.com/DaultonTruett/Disease_Diagnosis)
Python application using PostgreSQL, Plotly/Dash, pandas, and scikit-learn to visualize a medical dataset and predict diagnoses from patient features.

### [3D_Scene_OpenGL](https://github.com/DaultonTruett/3D_Scene_OpenGL)
A modern OpenGL application rendering a textured 3D scene built from primitive shapes, with directional and point lighting and keyboard/mouse camera movement. (C++)

## Experience

**Software Developer Intern — Permusoft Corporation** (2023–2024)
Built a Python CI/CD pipeline automating iOS app delivery and a REST API, working with a senior developer in Git/Bitbucket workflows. Cut App Store metadata update time from roughly an hour to 15–20 minutes.

## Toolbox

- **Languages:** C, C++, Python, TypeScript, JavaScript
- **Systems:** Linux, POSIX APIs, pthreads, libvirt, KVM/QEMU
- **Backend / web:** Node.js, Express, Angular, Django, REST APIs
- **Data:** PostgreSQL, MongoDB, Redis
- **Cloud / tools:** AWS (EC2, S3), Nginx, Cloudflare, Git, Docker (academic projects)

## Get in touch

- LinkedIn: [linkedin.com/in/daulton-truett](https://www.linkedin.com/in/daulton-truett/)
- ParaStudy: [parastudy.us](https://parastudy.us)
