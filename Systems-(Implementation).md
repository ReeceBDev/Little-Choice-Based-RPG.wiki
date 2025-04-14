WIP.


Notes:

- Systems must be singleton. This is because some systems' logic is used by other systems. All logic relies upon the pre-requisite system instantiation. Each time the system logic needs to be called the entire system is re-instantiated. Re-instantiation makes it clear that each system operates as a single unit. (Re-instantiation of a singleton is done instead of splitting the logic up into an independent static class.)