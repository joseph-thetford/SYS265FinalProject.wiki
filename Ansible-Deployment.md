## Yum Package Installation

* Create a .yml file in the roles with the following:

![image](https://user-images.githubusercontent.com/54678845/80437318-4aa29c00-88cf-11ea-84aa-1626bbee00a9.png)

* Make the following changes to inventory.txt (changes highlighted)

![image](https://user-images.githubusercontent.com/54678845/80437857-c05b3780-88d0-11ea-9f6e-4806e8aa86da.png)

* _ansible-playbook -i inventory.txt roles/tmux.yml_

![image](https://user-images.githubusercontent.com/54678845/80437414-8178b200-88cf-11ea-8663-a17669354863.png)

## Local Linux User Creation

We were unable to get this to work

## Domain User Creation

* Create a domainuser.yml file with the following

![image](https://user-images.githubusercontent.com/54678845/80443062-55aff900-88dc-11ea-9bad-d127595f2ae8.png)

* Edit inventory.txt to reflect the following changes

![image](https://user-images.githubusercontent.com/54678845/80443123-83953d80-88dc-11ea-889c-a0f4ab0461d2.png)

* _ansible-playbook domain -i inventory.txt roles/domainuser.yml --ask-pass_

![image](https://user-images.githubusercontent.com/54678845/80442372-bb9b8100-88da-11ea-9e15-3cd00a7cf74b.png)