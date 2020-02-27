# Library Wiki
## Sections
- [Process](#Process)
- [Assumptions](#Assumptions)
- [Implementation](#Implementation)
- [Technology Choices](#Technology-Choices)
- [Improvements](#Improvements)

### Process
I initially started with a server / client implementation and then reevaluated that an API structure offered more flexibility. I then spent time into researching which applications I should use and decided to go with Flask and uWSGI. I then was able to set up the app structure with the library routes and defining the `wsgi.ini` file with the different options. I then began adding tests and functionality for the endpoints.

### Assumptions
My initial questions were:
- Should the data persist across server restarts?
- How should rounding be handled?
- How should these functions be accessed (API, server/client program)?
- Should the addAction function have a response?

I implemented this library so that the data does not persist across server restarts. This could be allowed by writing data to a file and accessing that file between restarts. I assumed rounding should work as normal so `7.4 = 7` and `7.5 = 8`. I assumed to structure this as APIs so that it provides more flexibility in testing. I assumed addAction returns a success message and an error if unsuccessful.

### Implementation
I implemented this by exposing 2 endpoints that can be accessed from many different clients such as Postman, curl through the terminal, or python tests. First the `wsgi.ini` file is executed which sets the socket to be localhost and the port to be 5000. This file also includes other settings such as enabling threads and defining the Flask app file. Then LibraryRoutes loads the routes which do some error handling and then calls into LibraryController which houses the route functionality and thread management and creation. The request comes into the LibraryController.handler function which creates a thread for each request and then continues to the route function. This then handles any errors thrown or returns the response

##### LibraryRoutes.py
The `libraryRoutes.py` contains the defined API routes `add-action` and `get-stats` and creates the Flask app and renames it to application to satisfy WSGI requirements. 

#### LibraryController.py
This file contains the functionality for each endpoint along with an inital handler function that creates a thread to handle each incoming request and passes along a queue which stores the expected response data. The data is stored in a dictionary where anytime a function reads or writes from this shared resource, first a lock must be acquired to prevent race conditions and other unexpected behavior. Then each route processes on data and then releases the lock and adds the response data into the queue.

##### LibraryController addAction
This function takes in the request data and multiprocessing queue. It transforms the request data into an object and then acquires the dataLock. Then it checks if the incoming action already exists in data. If it does, it updates the count, computes the new average, and time values. Otherwise it initializes the action and sets the count to 1. Then it releases the lock and adds a success message to the queue.

##### LibraryController getStats
This function takes in a multiprocessing queue which is used to return the response data out of the thread. It first acquires the dataLock and then iterates through the data dictionary, creates a new dictionary that includes each action and its average. Then it appends this to the final list of actions that gets added to the queue. Then the lock is released.

### Technology Choices
I chose Flask because it is very lightweight, easy to setup and has good documentation. This was great to get started with, but I quickly realized for this to be exposed in a production environment, there needed to be a more robust interface that provided better performance and security. I chose uWSGI because of the performance enhancements it offered as well as a more robust interface.

### Improvements
I would move the data storage into a database so that data can be persisted. I would also implement a Redis cache so as to increase data retrieval performance and also ensure the database included indexes on fields.

I would also reevaluate the method that threads are created and possibly use uWSGI dynamic thread allocation algorithms such as spare or busyness. Also I think the thread allocation could be improved by initially creating x many threads and once they have completed instead of killing the threads, putting them to sleep and then waking them up when needed.

I would use data performance analysis tools to analyze the average load on the server to determine a better initial thread allocation.

I would reorganize how the files are structured but storing everything in a `v1` folder to allow for future versioning. I would also include a sub test directory to store test files and test data. I had trouble implementing this because with python I would have had to create an `__init__.py` file for each directory to initialize modules at that directory level so they could be imported into other directories.