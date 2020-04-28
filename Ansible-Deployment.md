## Yum Package Installation

* Create a .yml file in the roles with the following:

![image](https://user-images.githubusercontent.com/54678845/80437318-4aa29c00-88cf-11ea-84aa-1626bbee00a9.png)

* Make the following changes to inventory.txt (changes highlighted)

![image](https://user-images.githubusercontent.com/54678845/80437857-c05b3780-88d0-11ea-9f6e-4806e8aa86da.png)

* _ansible-playbook -i inventory.txt roles/tmux.yml_

![image](https://user-images.githubusercontent.com/54678845/80437414-8178b200-88cf-11ea-8663-a17669354863.png)

## Apt Package Installation
* Create apt.yml with the following:

![image](https://user-images.githubusercontent.com/54678845/80443953-6cefe600-88de-11ea-9316-e821392c473c.png)

* Edit inventory.txt to reflect the following:

![image](https://user-images.githubusercontent.com/54678845/80443998-885af100-88de-11ea-9f3b-6a2b8d8a4577.png)

* _ansible-playbook -i inventory.txt roles/apt.yml --ask-pass_

![image](https://user-images.githubusercontent.com/54678845/80443928-5ea1ca00-88de-11ea-8d50-667f2a15614f.png)

## Local Linux User Creation

We were unable to get this to work

## Domain User Creation

* Create a domainuser.yml file with the following

![image](https://user-images.githubusercontent.com/54678845/80443062-55aff900-88dc-11ea-9bad-d127595f2ae8.png)

* Edit inventory.txt to reflect the following changes

![image](https://user-images.githubusercontent.com/54678845/80443123-83953d80-88dc-11ea-889c-a0f4ab0461d2.png)

* _ansible-playbook domain -i inventory.txt roles/domainuser.yml --ask-pass_

![image](https://user-images.githubusercontent.com/54678845/80442372-bb9b8100-88da-11ea-9e15-3cd00a7cf74b.png)