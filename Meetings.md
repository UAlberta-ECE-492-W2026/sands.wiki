## 1/14/2026
* We reviewed the FM-index and exact matching algorithms
* Goal to to exact sequence a full human genome at the 1M reads/s over multiple FPGAs
* Stretch goal is to do inexact matching too
* Not sure about using AWS F1 instances or lab provided instances, we will decide in the lab
* To start, we will fill out all the boring parts of the project proposal response

## 1/20/2026
* AWS implementation is the current front-runner - continue R&D in this domain
* Primary constraint is memory required to store BWT
* Confirmed viability with Steven - additional documentation required outlining a roadmap to implement using on-prem hardware
* Consider setting up periodic client meetings
* Confirmed that each member has implemented foundational algorithms at software level
* PRD is 60% completed

## 1/30/2026
* Set up IAM for each team member
* Aidan presented how to launch AWS EC2 instances and SSH into the VM
* AWS billing overview
* Noah: Installed Vivado and plans to implement FM index
* Alastair: Read AWS F2 [documentation](https://awsdocs-fpga-f2.readthedocs-hosted.com/latest/index.html) and do minimal project as suggested in documentation
* Aidan: Document AWS processes (EC2), look into SAM and BAM file formats
* Jack: Initial setup of PDD
* Initialized project management flow using GitHub issues/roadmap