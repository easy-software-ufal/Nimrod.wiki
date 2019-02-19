# Suggesting Equivalent Mutants Through Automated Behavioral Testing
### Published at: X 
### Authors: 

***



* **Overview**

Mutation testing is a technique to evaluate the quality of a test suite. 
It has attracted a lot of interest because of its reputation as a powerful adequacy criterion for test suites and for its ability to guide the test case generation.
However, the presence of equivalent mutants increases costs, hindering its usage in industry. 
An equivalent mutant is syntactically different from the original program but has the same behavior. 
Thus, this mutant is useless to the mutation analysis. 
The manual labor cost to identify equivalent mutants is usually high and error-prone.
In this context, existing techniques to automatically identifying equivalent mutants suffer from performance and scalability issues. 
In addition, few solutions can be automated and integrated into existing mutation testing tools. 
To minimize this problem, we introduce Nimrod, a technique to suggest equivalent mutants. 
Our technique is based on automated behavioral testing, which means test cases based on the actual behavior of the original program. 
Nimrod performs static analysis to automatically generate tests directed for the entities impacted by the mutation. 
For each mutant analyzed, our technique can suggesting the mutant as equivalent or non-equivalent.
In the case of non-equivalent mutants, Nimrod provides the test capable of killing it.
To evaluate the technique, we execute it against a set of mutants manually classified in previous work as equivalents and non-equivalents. 
The results indicate that the technique is very effective in suggesting equivalent mutants.
It has reached more than 92% in five of the eight subjects studied.
Close to 80% in two subjects studied and in only one subject the performance was below 50%.
We believe that our technique is an effective and practical technique to suggest equivalent mutants.

* **Subjects**
  * bisect
  * commons-lang
  * joda-time
  * pamvotis
  * triangle
  * xstream

* **Results**


* **Replicate**

This is a step-by-step to replicate this study (in a Linux/Ubuntu environment).
  1. Download and Install VirtualBox and Vagrant

    $ sudo apt install virtualbox
    $ sudo apt install vagrant

  2. Create a directory and start vagrant 

    $ mkdir <path>/nimrod-experiment
    $ cd <path>/nimrod-experiment
    $ vagrant init ubuntu/bionic64

  3. Download the bootstrap script 

    $ wget <URL>

  4. Change the Vagrant file to identy (and execute) the bootstrap script  

    Vagrant.configure("2") do |config|
      config.vm.box = "ubuntu/bionic64"
      config.vm.provision :shell, path: "bootstrap.sh"
    end

  5. Execute the new VM and wait (a few minutes).    

  6. Check the results available at:

    $ cat results/...
