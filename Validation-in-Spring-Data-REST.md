# Validation in Spring Data REST

Integrating validation with the Spring Data REST Exporter is as easy as simply defining an instance of a [Validator](http://static.springsource.org/spring/docs/3.1.x/javadoc-api/org/springframework/validation/Validator.html). There is an ApplicationListener that that looks for these Validator instances on startup and wires them to the correct RepositoryEvent based on the bean name.

For example, to validate entities before they are saved to the Repository, you only need to define a Validator instance in your ApplicationContext with a name that starts with "beforeSave".

    <bean id="beforeSavePersonValidator" class="com.mycompany.domain.validators.PersonValidator"/>

All the events dicussed in [Handling ApplicationEvents in the REST Exporter](wiki/Handling-ApplicationEvents-in-the-REST-Exporter) can be validated.

If any errors are found during validation, a RepositoryConstraintViolationException will be thrown, resulting in a 400 Bad Request.
