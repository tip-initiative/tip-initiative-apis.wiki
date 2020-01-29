# Welcome to the tip-initiative-apis wiki!

So you want to help and are looking for a simple guide? You've come to the right place. We hope this documentation serves as a good first step!

First, you may want to familiarize yourself with the TIP initiative and the
group working on the technical aspects of it. The documentation is
conveniently located here: [TVB TIP Links](https://www.tvb.org/Public/AutomatedTV/TVInterfacePractices(TIP)Initiative.aspx)
. And the charter is located [here](https://docs.google.com/document/d/1szWTZwmWSDvqTYJuONhgwSEKzmtc8jBs28OSc8kggH8/edit).

The next step will likely be some basic tooling and some pointers on how all
of this works, in case you don't already know.  Don't worry if the information
becomes a little confusing. There are a number of people from the group
who can help orient you and there are checks to prevent accidents from
adversely affecting the code-base, so don't be scared.

## Tooling

[Microsoft Visual Studio Code](https://code.visualstudio.com/) -- A good text
editor is all you need to alter the code in this repository, but if you want
syntax highlighting and additions that make life a little easier, you may want
to use an actual editor like this free tool we recommend--Visual
Studio Code.

[VS Code YAML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
is the VS Code extension that will give you the syntax highlighting for YAML.
Syntax highlighting changes the color of the words in a document to indicate
its syntactic function.

[VS Code Open API (Swagger)
Editor](https://marketplace.visualstudio.com/items?itemName=42Crunch.vscode-openapi)
is the extension that will allow you to navigate the OAS document more easily
and verify that the code is written correctly.

[SourceTree - Git GUI](https://www.sourcetreeapp.com/) that can make
interacting with GIT a little bit easier if the command line interface (CLI)
of GIT is intimidating.  There are a number of GIT GUIs out there, and VS
Code even has extensions that make life easier all in the same tool. Some
are better than others when it comes to features and ease of use and
this recommendation is a good start.

[OAS Code Generators](https://github.com/OAI/OpenAPI-Specification/blob/master/IMPLEMENTATIONS.md)
- An exhaustive list of code generating tools. These tools can create stub
  code to ramp-up development against TIP specifications. Below are a couple
  of vendor favorites. 
* [NSwag](https://github.com/RicoSuter/NSwag) - NSwag is a Swagger/OpenAPI 2.0
  and 3.0 toolchain for .NET, .NET Core, Web API, ASP.NET Core, TypeScript
  (jQuery, AngularJS, Angular 2+, Aurelia, KnockoutJS and more) and other
  platforms, written in C#.
* [openapi-generator](https://github.com/OpenAPITools/openapi-generator) Code
  generation for server stubs and client SDKs. It also provides a command line
  utility for validating OpenAPI syntax (openapi-generator validate). Circleci
  is currently running openapi-generator validate on all incoming Pull Requests,
  you can run these same tests locally before pushing changes.
 

## Technical Documents

Here are a list of documents you may want to familiarize yourself with in
order of importance when contributing to this repo. 

[TIP Initiative Google Doc](https://docs.google.com/spreadsheets/d/1J1v6ol6hSEWSlUPF4ZPMq-TMc_See3ZprvwjS_HqZic/edit#gid=221363020)
details out the properties that are or will be included in this code base.

[GIT Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
gives you and introduction in how GIT specifically works and how version
control systems (VCS) work in general. 

[Open API Specifications 3.0](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md)
is the structure the TIP initiative follows when creating TIP API
specifications.

API style follows the Microsoft API developer guidelines
https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md
- Apply lowerCamelCase to all elements
- Apply capitalization to all words introducing an array objects "Audience Details"
- Apply capitalization to all words in an objects name "Audience"  
