# Calc-Ask

## Description
Calc-Ask is a console-line app that helps it's user to solve arithmetic tasks utilizing AI-agent based on Google Gemini. The Agent employs a ReAct (Reason → Act → Observe) pattern receiving users request, processing it, utilizing in-built tools, repeating the process until the final answer will be ready. 
The Calc-Ask will mainly concentrate on solving the mathematical tasks, as such it will contain tools like calculator and unit-converter, ensuting the basic need coverage for various arithmetic problems. 

## Preliminary Requirements
The system's code will be written in python. Hence the installation of the latest version of python will be desirable. Moreover, it is definite that the libraries like google.genai and math will be used in the development of the Agent, those and other libraries and dependencies will be mentioned in the 'Requirements.txt' document in this repository. 
One of the most delicate aspects in this project is a dependency on an Google API-key, that will not be provided with the system (as the development of the system cannot support any financial costs and sharing developer's API-key is undesirable from many standpoiants). The users will have to either input their API-key or set it a system variable, following the instruction that will be provided with the deployed version of the system. 

