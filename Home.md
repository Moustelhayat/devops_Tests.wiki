Welcome to the devops_Tests wiki!



 1. Challenge #1

A 3 tier environment is a common setup. Use a tool of your choosing/familiarity create these resources. Please remember we will not be judged on the outcome but more focusing on the approach, style and reproducibility.

**** Answer 1

As regarding the 
3 tier environment setup, i would be implementing a similar approach to the following: 

[Link to ansible AWS automation](https://github.com/Moustelhayat/devops_Tests/tree/master)  

I choose Ansible for the ease it give me on managing playbooks and automate deployments.

**** Answer 2

A solution with ECS to perform orchestration and containerized application is also highly recommended.



2. Challenge #2

Summary

We need to write code that will query the meta data of an instance within aws and provide a json formatted output. The choice of language and implementation is up to you.

Bonus Points

The code allows for a particular data key to be retrieved individually

**** Answer 1

there are many ways to retrieve data from an aws instance, the easiest and most common:

- locally  through  the following URI executing a CURL command over could give us details about the instance:  

curl -H Metadata:true "http://ip-address/metadata/instance?api-version=2020-02-04"

**** Answer 2
-Using elasticbeanstalk

aws elasticbeanstalk describe-configuration-settings --environment-name my-env --application-name my-app

**** Answer 3
- the solution i might prefer to implement is using  standard SQL on AWS CLI

 Example:

SELECT
    resourceId,
    resourceType,
    configuration.instanceType,
    configuration.placement.tenancy,
    configuration.imageId,
    availabilityZone
WHERE
    resourceType = 'AWS::EC2::Instance'
    AND configuration.imageId = 'ami-12345'  




3. Challenge #3

We have a nested object, we would like a function that you pass in the object and a key and get back the value. How this is implemented is up to you.

Example Inputs

object = {“a”:{“b”:{“c”:”d”}}}

key = a/b/c


object = {“x”:{“y”:{“z”:”a”}}}

key = x/y/z

value = a

**** Answer 1

With Nested object it's highly recommended to use LODASH 

var object = {"a1": { "b1": { "c1": "d1" }}};
console.log("Result at 'a1.b1.c1': ",_.get(object, 'a1.b1.c1'));
console.log("Result at 'a1.b1.nonexistent key': ",_.get(object, 'a1.b1.nonexistent', "default result"));
var object2 = {"x1":{"y1":{"z1":"a1"}}};
console.log("Result at 'x1.y1.z1': ",_.get(object2, 'x1.y1.z1'));

