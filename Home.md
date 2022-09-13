We are going to build an application that is meant to be a sort of status checker for some
common websites that exist online. The application continuously polls the status of these
websites and exposes APIs to retrieve the information.
Requirements
### The application should expose an API using which we can submit lists of websites to monitor

 * Implement an HTTP server and expose it on a port eg: 3000
*  Expose an API endpoint (hint: POST /websites) and accept the list of websites in the request body as an array
*  Save the list of websites in an in-memory map.
1. The application should monitor the status of all submitted websites every 1
minute
*  Create a go routine which loops over all the websites and checks if they are responding to HTTP traffic (hint: status code 200). If yes, the website can be considered as UP, otherwise DOWN. Once the status check is done for all websites, sleep for 1 minute and continue this process forever.
* Status checks of N websites can be done concurrently using goroutines to improve performance.
*  The status of each website can be saved in the same in-memory map where thelist was stored.
2. The application should expose an API using which we can see the status of all
websites. It should also support passing the name of a specific website and then it
should only return the status of that particular website
*  Expose an API endpoint (hint: GET /websites) which returns an array of websites
with their current status
* Support a query parameter in API (hint: GET
/websites?name=www.facebook.com) which then returns the status of the given
website