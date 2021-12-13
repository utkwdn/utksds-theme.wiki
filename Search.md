Originally, we were planning to implement the site search utilizing the Google API. The cost was prohibitive, so I dug into the free offerings available through the Google CSE. I initially had success using the CSE search area and results area and customizing everything in the CSE control panel. I met most of our goals doing that — refinements allowed me to implement tabs so a single search query could search *.utk.edu, faculty.utk.edu, and calendar.utk.edu/event. The This Site tab was more problematic, but it was implemented for www by putting in a refinement called This Site and mapping it to www.utk.edu in the CSE. The only solution I could figure out for putting the search interface in the theme and making it applicable to all UTK sites was to either use the Google API or create a new CSE for every site using the theme. Neither were desireable, but I developed a search interface using the Google API as a proof of concept. The thought being we use www to get real metrics on search and use those along with the proof of concept to make a case for paying for the API.

The Programmable Search Element API (the free CSE) has examples of different interface layouts: https://developers.google.com/custom-search/docs/element#layout. The Results Only Search via Searchbox was intriguing. It seemed to have promise for allowing use greater control over the look and feel of the search form, if not the results. Unfortunately, the above link is the only place in any of the CSE documentation that the possibility is even mentioned. Luckily, Google's demo has all the javascript in-line that's needed to implement it. The javascript is actually really simple:

1. First you identify the ID of your form's input field.
2. Next you identify the gname of the results div.
3. Last, you pass the query from the input field to the results gname.

I realized that not only could we have as many results divs as we wanted (as long as they had different gnames), we could also programmatically add values to the query string. We could pass one the query plus site:(the current hostname). We could send another one the query plus site:faculty.utk.edu, etc. This would make one CSE universal to all the UTK sites, and there would be no need to use the API to return results specific to a given site's domain. All that we'd need to do is put each results div in a separate, appropriately labeled tab.

This approach has two points to keep in mind. It relies on window.location.hostname to get the current hostname. If future browser versions deem that a security risk, we'll need to rethink how we provide the This Site tab with the current site. Second, it takes one base query string and runs it four times with extra parameters. This means that from an analytics standpoint, the CSE will look like it's being used 4x more than it actually is.

## Search Conflicts

When the following four lines of code are present on a page, they prevent the Google CSE from completely executing a search query. An overlay that says Loading appears with a counter for how many seconds have elapsed. It never finishes.

`<script src=“https://fw.cdn.technolutions.net/framework/base.js?v=20210624”></script>`
`<link rel=“stylesheet” href=“https://fw.cdn.technolutions.net/framework/base_safe.css?v=20210624”>`
`<link rel=“stylesheet” href=“https://slate-technolutions-net.cdn.technolutions.net/register/embed.css?v=20210624-637290163208662140”>`
`<script src=“https://slate-technolutions-net.cdn.technolutions.net/register/embed.js?v=20210624-637623962238732968”></script>`