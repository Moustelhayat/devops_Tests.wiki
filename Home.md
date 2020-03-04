Welcome to the devops_Tests wiki!


***

 1. Challenge #1
***



_**** Answer 1_

As regarding the 3 tier environment setup, i would be implementing a similar approach to the following: 

[Link to ansible AWS automation](https://github.com/Moustelhayat/devops_Tests/tree/master)  

I choose Ansible for the ease it give me on managing playbooks and automate deployments.

_**** Answer 2_

A solution with ECS to perform orchestration and containerized application is also highly recommended.



***

2. Challenge #2

***


_**** Answer 1: Using Curl locally_

there are many ways to retrieve data from an aws instance, the easiest and most common:

- locally  through  the following URI executing a CURL command over could give us details about the instance:  

`curl -H Metadata:true "http://ip-address/metadata/instance?api-version=2020-02-04"`

_**** Answer 2 Using Elasticbeanstalk_

`aws elasticbeanstalk describe-configuration-settings --environment-name my-env --application-name my-app`

_**** Answer 3 Using a standard SQL on a DB_

- the solution i might prefer to implement is using  standard SQL on AWS CLI

 Example:

`SELECT`
    `resourceId,`
    `resourceType,`
    `configuration.instanceType,`
    `configuration.placement.tenancy,`
    `configuration.imageId,`
    `availabilityZone`
`WHERE`
    `resourceType = 'AWS::EC2::Instance'`
    `AND configuration.imageId = 'ami-12345'  `




***

3. Challenge #3

***



_**** Answer_ 

With Nested object it's highly recommended to use LODASH 

`var object = {"a1": { "b1": { "c1": "d1" }}};`
`console.log("Result at 'a1.b1.c1': ",_.get(object, 'a1.b1.c1'));`
`console.log("Result at 'a1.b1.nonexistent key': ",_.get(object, 'a1.b1.nonexistent', "default result"));`
`var object2 = {"x1":{"y1":{"z1":"a1"}}};`
`console.log("Result at 'x1.y1.z1': ",_.get(object2, 'x1.y1.z1'));`

