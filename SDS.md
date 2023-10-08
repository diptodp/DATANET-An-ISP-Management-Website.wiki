# Use case specifications of the use cases

## Use Case Title: View Billing History
Actor: Customer

Scenario/Description:
The customer wants to view their billing history.

 Precondition:
 * The customer is logged into the ISP management website.

 Postcondition:
 * The customer can view their billing history, including the date, amount, and type of each charge.

 Exception:
 * If the customer is not logged in, they will be prompted to log in before they can view their billing history.

## Use Case Title: Pay Bill Online
Actor: Customer

Scenario/Description: The customer wants to pay their ISP bill online through an online payment gateway.

 Precondition:
* The customer is logged into the ISP management website and has a valid payment method on file.

Postcondition:
* The customer has paid their ISP bill and their account is up to date.

Exception:
*  If the customer is not logged in or does not have a valid payment method on file, they will be prompted to do so before they can pay their bill online.

## Use Case Title: View Network Usage
Actor: Employee, Admin

Scenario/Description: The employee or Admin wants to view the network usage of a specific customer.

 Precondition:
* The employee and admin is logged into the ISP management website and has selected a customer from the list of customers.

Postcondition:
* The employee and Admin can view the network usage of the selected customer, including the total amount of data used, the types of applications used, and the peak times of usage.

Exception:
*  If the employee is not logged in or has not selected a customer, they will be prompted to do so before they can view the customer's network usage.

## Use Case Title: Manage Customer Accounts
Actor: Employee, Admin

Scenario/Description: If the employee and Admin wants to manage a customer's account, such as changing their service plan, suspending their service, or terminating their service.

 Precondition:
* The employee and Admin is logged into the ISP management website and has selected a customer from the list of customers.

Postcondition:
* The employee has made the necessary changes to the customer's account.

Exception:
*  If the employee is not logged in or has not selected a customer, they will be prompted to do so before they can manage the customer's account.

## Use Case Title: Choose Pack
Actor: Customer

Scenario/Description: The customer wants to select an internet service plan.

 Precondition:
* The customer is logged into the ISP management website.

Postcondition:
* The customer has selected an internet service plan and can proceed to checkout.

Exception:
*  If the customer is not logged in, they will be prompted to log in before they can select a plan.

## Use Case Title: View Customer Profile
Actor: Admin

Scenario/Description: The admin wants to view the profile of a specific customer.

 Precondition:
* The admin is logged into the ISP management website and has selected a customer from the list of customers.

Postcondition:
* The admin can view the profile of the selected customer, including their contact information, service plan, and account status.

Exception:
* If the admin is not logged in or has not selected a customer, they will be prompted to do so before they can view the customer's profile.

## Use Case Title: Assign Complaint
Actor: Admin

Scenario/Description: The admin wants to assign a complaint to a specific employee.

 Precondition:
* The admin is logged into the ISP management website and has selected a complaint from the list of complaints.

Postcondition:
* The complaint has been assigned to the selected employee and the employee has been notified of the assignment.

Exception:
* If the admin is not logged in or has not selected a complaint, they will be prompted to do so before they can assign the complaint.

## Use Case Title: File Complaint
Actor: ustomer

Scenario/Description: If customer wants to file a complaint against any issue.

 Precondition:
* The customer is logged into the customer complaint system.
* Customer must have to registered.

Postcondition:
* The customer has filed a complaint with the company.

Exception:
* The customer is not eligible to file a complaint. For example, the customer may have an outstanding balance or may have violated the ISP's terms of service.
* The complaint is not specific enough. For example, the customer may simply say that they are unhappy with their service without providing any specific details about the problem.


