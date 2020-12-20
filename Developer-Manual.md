# Introduction

Tax filing software that helps students to file taxes the first time through a simple interview process without involving themselves in complicated maths.

# Requirement

Software testing needs to have sample test inputs in the test/data folder in the required name to execute test cases.

# Assumption

● User should be able to enter his/her basic details like First name, Middle name(s), Last name, Social Insurance Number, Sex, Date of birth.

● Users should be able to provide basic income details like Marital status, Change of Marital Status, Where do you live in Canada, RRSP/PRPP, Employment Income: T4, Employer's name.

● Users should be able to provide T2202 Tuition and Enrolment details like Name of Institution, School type, Student number, Course, Session, Amount.

● Users should be able to opt-in for benefits like OTB Benefits, GST/HST credits, Child Care benefits.

● The software should calculate the taxes based on the details provided by the user with the maximum benefits and returns.

● The software should be able to display the results of the tax calculation.

● The software should be able to populate the results into a PDF file.


# Program Flow

![](https://raw.githubusercontent.com/prathmeshranaut/Group_A_TaxFilingSoftware/main/doc/Tax_filing_software-Page-final.jpg)

[Click here to view the flowchart](https://raw.githubusercontent.com/prathmeshranaut/Group_A_TaxFilingSoftware/main/doc/Tax_filing_software-Page-final.jpg)

The main.c will call all functions and get the necessary input from the user. It will calculate the tax and display the summary of tax returned at the end of the program. 

# Documentation

Complete documentation of the source code can be found in doc folder.