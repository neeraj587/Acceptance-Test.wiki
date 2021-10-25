# 1. Introduction
An acceptance test is a formal description of the behaviour of a software product, generally expressed as an example or a usage scenario.

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Acceptance.png" height="300">
</kbd>

### Tool: Cucumber
This tutorial shows how you can write acceptance tests using the [Cucumber tool](https://cucumber.io/docs/guides/10-minute-tutorial/#create-an-empty-cucumber-project) in a Behaviour-Driven Development approach. Following would be the key learnings:
* Install Cucumber
* Write Scenario using the Gherkin syntax
* Write step definition in Java
* Run Cucumber
* Basic workflow of Behaviour-Driven Development (BDD)

# 2. Setup 
You need the following:

* [Java SE](https://www.oracle.com/java/technologies/downloads/)
* A build tool. You can choose between:

  * [Maven](https://maven.apache.org/index.html): We assume you have maven project setup, if not please refer [refer](https://www.vogella.com/tutorials/EclipseMaven/article.html). We'll be using a maven project for the tutorial.
  * [Gradle ](https://gradle.org/install/)
  * [Eclipse](https://www.eclipse.org/)
    * [Cucumber Eclipse](https://cucumber.github.io/cucumber-eclipse/)

Please follow the instructions [here](https://www.javatpoint.com/install-cucumber-eclipse-plugin) to install the cucumber plugin in your eclipse. 

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Cucumber_setup.png" height="300">
</kbd>

Create a new maven project with the following details:

* groupid: <kbd> org.apache.maven.archtype(quick-start) </kbd>

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/maven_project.png" height="300">
</kbd>

* Update the dependencies and properties of your POM file from [here](https://github.com/cucumber/cucumber-java-skeleton/blob/main/pom.xml).

# 3. BDD (Behaviour-Driven Development)
BDD is a way for software teams to work that closes the gap between business people and technical people by:

* Encouraging collaboration across roles to build shared understanding of the problem to be solved
* Working in rapid, small iterations to increase feedback and the flow of value
* Producing system documentation that is automatically checked against the system’s behaviour

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/BDD.png" height="300">
</kbd>

For more please take a reference from [here](https://cucumber.io/docs/bdd/).


