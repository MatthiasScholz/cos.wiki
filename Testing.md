# Overview

This page should line out testing concepts applied in this project.

# Evaluation

First step is to pick a powerful, but easy to use and setup testing framework.

## Terratest

* https://github.com/gruntwork-io/terratest

A go library to write tests for terraform, packer and docker.

### Evaluation

Made for terraform.

It is golang.


## Kitchen-Terraform

There is a toolset to test infrastructure setups done with Chef. This plugin extends the test capabilities for terraform.

* https://github.com/newcontext-oss/kitchen-terraform

### Evaluation

Setting it up involves many steps and creates files all over your computer ( like: ruby, bundler, Gemfile ). 

Furthermore looking at the first test example reveals the expression of the whole infrastructure just in a different language.

It uses Inspec. There is a competitor called serverspec. It is not clear which one is the future.

It is based on ruby.

Kitchen.CI was made to evaluate Chef infrastructure definition.

### Conclusion

From my perspective the setup is too complicated hence the maintenance will be complicated too.

A tool made for Chef made fit for terraform - this does not sound like a straight forward solution.

For now ( 2019-06-20 ) Kitchen-Terraform does not seem the right fit for this project.
