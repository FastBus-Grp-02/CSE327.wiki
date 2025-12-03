**Project Name: FastBus**
Author: Md Al Amin Anick

**Python Naming Conventions Guideline**

**General Rules:**
* Use descriptive, meaningful names.
* Avoid random words unless widely known.
* Use lowercase letters, underscores, and capitalization consistently.
* Names should reflect purpose, not implementation details

**Naming Styles Overview:**
<img width="609" height="522" alt="NS" src="https://github.com/user-attachments/assets/afd7bb82-9f19-4b33-9f24-6f5fe8d4ce55" />


**Special Naming Rules:**
* Avoid single-letter names.
* Booleans: start with is_, has_, or can_→ is_active, has_error.
* Exceptions: class names should end with Error → FileNotFoundError.
* Functions returning bool: use question-like phrasing → is_valid(), has_access().


**Pros & Cons:**

Pros:
* Makes code consistent and professional.
* Improves readability and collaboration.
* Easier debugging and maintenance.

Cons:
* Can feel strict for quick prototypes
* Requires discipline across teams
* May take time to learn naming rules

**Quick Example**

class BusTicket:
    
    MAX_SEATS_PER_TICKET = 6
    
    def __init__(self, passenger_name, ticket_id):
        self.passenger_name = passenger_name
        self.ticket_id = ticket_id
        self.is_valid = False
    
    def validate_ticket(self, bus_id):
        if bus_id.startswith("BUS"):
            self.is_valid = True
            return True
        return False