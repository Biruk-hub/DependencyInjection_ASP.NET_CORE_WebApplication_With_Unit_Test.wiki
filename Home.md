[[_TOC_]]


# Introduction


The most challenging thing I found during my learning process is to apply a unit test to my .Net Core website project. When I heard about dependency injection, my mind forced me not to deal with it; why? , it’s because of the name and the concept behind it. But on the other hand, I need to make sure my application works fine during the deployment stage. To do that, I decided to write a few unit tests on my project. Since I use ORM to the data source, applying unit tests becomes harder. So at this time, I decided to face my fear and find a solution and learn the concept of dependency injection (DI); I believe this research will help you have a clear understanding of (DI) and possible ways to apply it in Unit Test.


# What is Dependency Injection (DI)

It is a software design pattern that enables the development of loosely coupled code.
What does it mean by loosely coupled code? In short, loosely coupled denotes a low degree of dependence on software components on each other, which makes two objects less independent. This type of design approach reduces the risk when one element is changed.

In addition, dependencies should be on interfaces because the interface allows the injector to tell the client which variables and methods are available during calls and provide necessary services. This technique enables the code to be extensible and easily testable.


# Types of Dependency Injection

there are three types of DIs

## 1. Constructor Injection 

- It is a process of using a constructor to pass the dependencies class.
- Preferred  to use if the class cannot work without a dependency 

## 2. Property Injection 

- The injection takes place using a property.
- Dependencies can also be injected by declaring an internal or public property.

## 3. Method Injection (Parameter-based Injection)

- Simple to inject by creating methods that accept dependency as an argument.
- They are preferred to use if the dependency needs to be renewed after each use.


# Benefit of using Dependency Injection

- Make the application more testable
- Decouple the application
- Control over a lifetime of dependencies
- Provide code reusability and maintainability

So far, you have an idea of what/why dependency injection is helpful in asp.net. Below you will find a sample project to show how easy and beneficial to use this design pattern/technique.

In this project, you will find all you need to know about how dependency injection work and how to use it in the unit test; I choose the MVC .NET Core project with an entity framework to record student data into the database. Before we begin, I expect you to have at least a basic knowledge of the Entity framework. If not, please check out this link before [EntityFramework](https://docs.microsoft.com/en-us/ef/core/get-started/overview/first-app?tabs=netcore-cli)

# NuGet Package used in this project

1. [Microsoft.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/6.0.0-preview.3.21201.2)
2. [Microsoft.EntityFrameworkCore.Tools](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.Tools/6.0.0-preview.3.21201.2)

and the complete project can be found [here](https://github.com/Biruk-hub/DependencyInjection_ASP.NET_CORE_WebApplication_With_Unit_Test)

**First**, let’s .reate a new .NET core MVC project and rename it StudentRecord. For this example, I am using the Entity framework and local database.

We will create one database model to store the student’s id, first name, and last name.

Since we use EntityFramework, we follow a code-first approach to creating a database. If you are not familiar with the code-first process, please do visit the link below. 
[A Simple Step to Entity Framework: Code First Approach](https://www.c-sharpcorner.com/UploadFile/a9d961/a-simple-step-to-entity-framework-code-first-approach/)

The most straightforward way to apply a code-first approach is simply needed to create a new Student.cs file inside the model folder and add student class in the database context class.


//create student class with a property of id, first name, and last name.

<IMG  src="https://lh5.googleusercontent.com/HGuItT8PzPm6sebjeyp4nMGg8H3OTrBggquX3ByOIP-FV2eiyv13wZ_tf_WbUkuY__oUonSps74FHEtpSYDmt3hE6WsrpP52JJSTIJ6-2UQywjohl2fx677j4YVXGlhS3CNgDIJL"  width="491"  height="154" style="margin-left:0px;margin-top:0px"/>

Now let’s create a database context class. So create StudentContext.cs inside Data folder

//add student model in to StudentContext class

<IMG  src="https://lh3.googleusercontent.com/EGoZGtLBQfabdvZG9qqRfQiqoPm6SDWUc2Ctot-XWw9m3MtBCimGA1PSPiV9CjRd3KtDADfNEtMZ5VrKdfO138fhxnH6PdpCAQZuRUgseVq9fHWzb0dVawM_qqyUkB6wFAspNgKN"  width="624"  height="173" style="margin-left:0px;margin-top:0px"/>

Now let’s create StudentRepository.cs class to do all the logic and IStudentRepository.cs interface to apply dependency injection later. Add both files into the Repository folder. 

//IStudentRepository

<IMG  src="https://lh5.googleusercontent.com/f-yFENAZDVXztEcrT9Sw2cPLIxKhCo8ZZuBv5iN50XuKfieCV2aO8tordbgXaEqnk9y25Gwj1Mf8w0vCvc8bGl6DXugxAvh8qxG0bfR735d6m1tKznoPfH19FgU5zIuzwlaKsBBp"  width="413"  height="160" style="margin-left:0px;margin-top:0px"/>

//StudentRepository

<IMG  src="https://lh5.googleusercontent.com/5-5hQ2d9iMu402Hvjs--VJXIqdbA4cKTJvEu5HP2cYSe7isudIew9SzLV_RlsjhP4S0vpEWD3WKtkH-8iD39M4EquamebbhjbQQgsLudWljVbtieEI66cWXCw0bbZo6gr_pmhvVC"  width="622"  height="501" style="margin-left:0px;margin-top:0px"/>

Now let’s add the interface into the Startup class. Doing this step enables the application to handle a dependency lifetime; first, let’s add the database connection string into the appsetting.json file and database context.


//add connection string into appsetting.json file

<IMG  src="https://lh5.googleusercontent.com/-Ftvc7tUAgxKZY7t8Uj3h4__MaxGlqAJEArkdah2I-r1fDMgmtkv0tjXb5wcRNW4VK9fwj_JF7RUhQQdO0-iOWkLwt1nGvoaBv2hQ9pVmZXn5MweIA5XJHWwdcLtyG7H41IXEBXr"  width="624"  height="212" style="margin-left:0px;margin-top:0px"/>

//configure startup file, inside ConfigureService method

<IMG  src="https://lh3.googleusercontent.com/zq_CtxDYFg6w_Bynqv3vFWPtXJRffzn8nKgv724C_LFyqUd86WahI70-vfsk-mOh4-vvSEJQLuYEGwHdiQ36KMKnWrS-jdDLBQ5ru0jFpECw6fuD2eqxFpQiCY-tHfIn4TJd9kCu"  width="624"  height="305" style="margin-left:0px;margin-top:0px"/>

If you take a look closer, I use AddTransient() Service lifetime to register dependency. The reason for that is because we are using an effortless application with minimal requests. This type of lifetime is created in each request and disposed of it at the end request. There are two more Service LifeTimes in ASP.NET. Check out the link for the detailed [Dependency injection in . NET](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#service-lifetimes)

The next step will be creating an API controller and apply the constructor injection principle. Add StudentsController.cs file inside the controllers folder.

//StudentsController

<IMG  src="https://lh5.googleusercontent.com/R42wbTYgnWQKVFDm88DkYus7hsoWzH4lae-unlfpO7gwsSeaY7ASHfx7UyC6xTVO5ViCu6GCicOjjyeURAKDPVtKTKyz6lJxxOz6TPoLzES4XbQxQ1vhkX_7Lo2xBgTdZGfQoQCA"  width="411"  height="489" style="margin-left:0px;margin-top:0px"/>

**By now, you have a working API that handles a few requests. The API we created can list all students, display students by id, and even make new student records in the database. Besides, all the methods depend on the IStudentRepsoitory interface; we choose to use constructor dependency injection because of that.**


**Writing tests for your project will help you get confidence in your product and save you a lot of pain and time. So far, we create a .net core web application, but we didn’t know if the code works appropriately or not unless we run and check manually. As I mentioned from the beginning, we will add a new project to run a simple unit test using dependency injection.**

**First, add a new NUnit project and install the following NuGet Package.**

1. [Microsoft.AspNetCore.Mvc.Core](https://www.nuget.org/packages/Microsoft.AspNetCore.Mvc.Core/)
2. [Microsoft.EntityFrameworkCore.InMemory](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.InMemory/6.0.0-preview.3.21201.2)

To make it simple, let’s add the StudentControllerTests.cs class to test the API controller. Inside the test class, configure database context using UseInMemoryDatabase() and configure/Create StudentsController class to access all methods.


//Configure DB context option and use a controller 

<IMG  src="https://lh4.googleusercontent.com/BaeHEJWKrD5Sq0GwdjMJ8FQq2bWYM7FGJHxDh7FPUstY4_OMOgLboWfQIt-1Q7IhI361W8cfIJkkOWNRN1jg79t-F78I6eSWNjwz5eiOPYaABIoMLK7ruST5Mx5RN9VWdU1JfTnq"  width="624"  height="212" style="margin-left:0px;margin-top:0px"/>

If you take a look, we have SeedData class to seed the database.

<IMG  src="https://lh3.googleusercontent.com/z2XyrzSm8NtzbYkKYhNlpmMfVOK2Nt4FFEy1fWQQUczMB-jjJMZ3oAWl8SGKFICaIXWiOp0ud0Ra2pfud_VvpeLFoGBbJQkMX0Di0sMgfU6zpuJmoCHphWjzG5hJNuBZcpxo05IY"  width="431"  height="463" style="margin-left:0px;margin-top:0px"/>

**_Finally, write a Unit Test and run._**

<IMG  src="https://lh5.googleusercontent.com/inMyrZUJ-6vgxpDsSoa6t0N4KB5k6uN4lym7t9B0xPXsISIOGdLx24RQ5xEJ_bs3Fclj7sUEJr_4IhY4d6Vldfza2SrV6wQtYQXgsOJhY4dkF9ZavqwXT4QXNfU1VJNbyvpRglWu"  width="450"  height="531" style="margin-left:0px;margin-top:0px"/>

<IMG  src="https://lh4.googleusercontent.com/NpNGZbZZ8dLRO0TQBgIk8mfH83-DZ0uP_ISOOQz6-yvFY5lFBGEnS20_kZAk_2c7Rzv-I65X3NSeBfenEXUfe7XWT6N3je_7FjXgGs7lklJTMj16n5MCvVOK4Iuxku_NPxnT5rRp"  width="508"  height="108" style="margin-left:0px;margin-top:0px"/>

# Conclusion

### Dependency injection is a powerful technique in programming that makes a class independent of its dependencies. Such practices lead a developer to write clean, easily maintainable, and loosely coupled code. Appling dependency injection in the testing environment will allow you to moke objects from the actual code. Thus, and because of that, writing unit tests to the project solution is much easier.  

# Reference source 

- [aspnet-core-dependency-injection](https://www.yogihosting.com/aspnet-core-dependency-injection/)
- [Microsoft Dependency-Injection](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [entityframeworkcore](https://entityframeworkcore.com/articles/carloscds-ef-core-dependency-injection)
- [Stackify.com/dependency-injection](https://stackify.com/dependency-injection-c-sharp/)
- [flawless-app-stories](https://medium.com/flawless-app-stories/dependency-injection-and-its-type-e1c8d5da46f3)

