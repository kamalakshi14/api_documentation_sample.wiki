## What is API?

API stands for application programming interface. API is used to communicate between two different software's. Two software's can interact to each other with help of API. This interface gives platform to process data transfers and functionalities for other third-party developers or different companies.

## API Documentation 

API documentation helps to increase API adoption. API documentation is documentation of functionality and usability of API. This can be considered as reference manual or guide that gives all information you need to work with it. 

Normal principles that are followed in technical writing are applied to APIs documentation as well. Mainly three basic principles such as clear, concise and consistent writing.

## Guidelines for writing API Documentation

- Follow standard template for organizing pages.
- Use factual writing style. Avoid using adverb and adjectives.
- Provide complete information about every module of API. 
- List all error messages in alphabetical order, identify level of the messages and specify some solutions for it.
- Provide code snippets for methods, resource or function. 
- Give some examples to state common use case.
- Draw some sequence diagrams or flowchart to state work flow of the system.
- Provide "Getting Started" guide to get them start with APIs.
- Provide performance and tuning information.
- Provide contact information for developer in case of any queries or other support.

## API Template 

For most of the API documentation follow template or similar organizational structure of API modules. This templates includes methods, functions or resources.

### Method_Name
Each method should have meaningful name. Meaningful name give developer insight about method. This includes description of method about what method does. Each method should start from the new page, this will be easy for developer to understand easily.

Example 
GET_Employee


### Syntax
Provide the code snippet of actual method call.

This is actual method call syntax.

`    // Build Get Employee REST API
    @GetMapping("{id}")
    @Operation(summary = "Get Employee By Employee Id REST API", 
    description = "Get Employee By Employee Id REST API is used to get a single Employee from the database")
	@ApiResponse(responseCode = "200", description = "HTTP Status 200 SUCCESS")
    public ResponseEntity<APIResponseDto> getEmployee(@PathVariable("id") Long employeeId){
    	APIResponseDto aPIResponseDto = employeeService.getEmployeeById(employeeId);
        return new ResponseEntity<>(aPIResponseDto, HttpStatus.OK);
    }`

![image](https://github.com/kamalakshi14/api_documentation_sample/assets/135496842/bc1c36cd-13ea-44e3-9c52-ccdb1fa23473)

Example of request and response to method

![image](https://github.com/kamalakshi14/api_documentation_sample/assets/135496842/c370682f-7741-4802-81ec-4d79c19d149f)

![image](https://github.com/kamalakshi14/api_documentation_sample/assets/135496842/a1122cb2-ae66-4b77-a3ca-31074e2e3d7d)


### Description
In this section, describe more information about method what it does. Describe functionalities and features available in each method. Developers are more interested in this section. 

GET_Employee method gives the details of employee like firstname, LastName, email, departmentCode and organizationCode.

### Parameters 
List all the parameters present in the method, in order of they appear in syntax.

Parameter 1 - Data Type
Write what parameter does in this method. Optional/required. Examples.

Parameter 2 - Data Type
Write what parameter does in this method. Optional/required. Examples.

Id - Integer
Id is the employee identifier. This field uniquely identifies employee.  
 
### Return Value 
Return value is value returned by method.

return_value - Data Type

Describe return value.

![image](https://github.com/kamalakshi14/api_documentation_sample/assets/135496842/a1122cb2-ae66-4b77-a3ca-31074e2e3d7d)

Given some examples of return type  
	
- id - Long

This parameter is employee id. Uniquely identifies employee.

- firstName - String

This is first name of the employee.

- lastName - String

This is last name of the employee.

- email - String

This is email of the employee.

- departmentCode - String

This is department code.

- organizationCode - String 

This is organization code. 

- departmentName - String 

This is department Name.

- departmentDescription - String

This is department description. 
	

### Error Messages 
List down all possible error messages that can returned by method with recommended solutions. 

Common REST response codes 
- 200 - ok (Request accepted )
- 201 - Create (Resource created)
- 400 - Bad Request
- 401 - Authorization error
- 404 - Resource not found
- 500 - Internal server error


## References
[1] https://document360.com/blog/api-documentation/

[2] https://assets.madcapsoftware.com/white-papers/White_Paper-The_Definitive_Guide_to_Creating_API_Documentation.pdf

[3] https://blog.hubspot.com/website/api-documentation

[4] https://stripe.com/docs/api/


