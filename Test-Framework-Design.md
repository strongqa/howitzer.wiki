We follow a few principles when designing our test framework:
* Test code should be of Production Quality!
* Since the test code should be of Production Quality, it means it needs to be designed and built using design patterns.
* This well-designed test framework should have proper abstraction layers. These abstraction layers help in many different ways:
    * Decouple test specification from test implementation
    * Provides greater level of re-usability
    * Easier in re-factoring
    * Easier to maintain and evolve the framework
    * Easier for all team members to ramp-up and work in a collaborative way on specific abstraction layers.
* Evolve your framework functionality and implementation. Keeping the end goal in mind, develop the framework as per requirements at that point in time. Do not attempt to build all the functionality in a single shot. More likely than not, you will end up building something that is not going to satisfy the future requirement.

See the diagram below for reference on different possible layers of a Test Framework.

----------------------------------------

                            Test Specifications 
                                     | 
                           Business functionality
                                     |
                            Domain functionality
                       (actions, verifications, rules)
                               ______|________
                             /       |         \
                        Pages -- Entities -- Resources
                           |_________|___________|
                               /           \ 
    Common API to talk with the product     |--Helpers/utilities
           Ex: Capybara                     |--Loggers
       __________/                          |--Resource Handlers  
      |--WebDriver                          |--Custom Reporter
      |--WebServices                        |--WebService Utilities 
      |--Poltergeist
      |--WebKit 

--------