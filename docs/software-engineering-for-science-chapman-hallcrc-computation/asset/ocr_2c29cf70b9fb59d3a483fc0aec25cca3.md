```
-- hosts: localhost
connection: local
vars_files:
  - ./openstack_config.yml

tasks:
  - name: Make sure the cloud instances are running
    nova_compute:
      state: present
      hostname: sprat({{ item }})
      image_id: "{{ os_image_id }}"
      with_sequence: start=1 end={{ nInstances }}
```

# Listing 8.3: Excerpt from the Ansible Playbook for deploying the Sprat Simulation on an OpenStack cloud.

out in a one-on-one fashion (with the exception of one interview in which we talked to two experts) in the expert's workplace.

Half of the sample were domain experts for PDE solvers and the other half were professional DSL developers. The domain experts were recruited by contacting professors of relevant research groups at Kiel University and GEOMAR Helmholtz Centre for Ocean Research Kiel. Candidates for the professional DSL developer group were selected from local industry. The actual involvement of these persons in DSL development was verified prior to conducting the interviews.

The group of domain experts consisted of one postdoc and three professors from research areas such as numerical analysis, optimization, and ocean modeling (all from different research groups). The professional DSL developers all had multiple years of experience with DSL design (one of them even authored a book on MDSE and DSLs) and were IT architects or consultants.

Two interview guides (one for the domain experts and one for the DSL developers) were developed based on four analysis dimensions deduced from our research question: _how do experts rate the functional and technical quality of the Sprat PDE DSL?_ These analysis dimensions are:

+   1. Software development in computational science (only for the domain experts)
+   
+   2. Learning material for DSLs
+   
+   3. Meta-model and syntax of the Sprat PDE DSL
+   
+   4. Technical implementation of the Sprat PDE DSL

Prior to the interviews, all interviewees were supplied with the source code of, code examples for, and a short written introduction to the Sprat PDE DSL