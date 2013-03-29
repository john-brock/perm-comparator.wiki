## Errors
### invalid_grant: ip restricted or invalid login hours
This is an OAuth login error that users will receive if they have Login IP Ranges configured on their profile, but the IP ranges do not include the PermComparator web host (Heroku). Even if the user's computer is within the allowed IP range and is successfully authenticated by Salesforce, PermComparator will not be able to access the grant if it is outside the allowed IP range. 

To resolve this issue, there are a few options below. The options range from the most to least secure. Consult with your IT and security organizations before making changes to your Login IP Ranges:

1. Advanced but most secure: Host your own PermComparator web app inside your allowed IP range. Pull down code from GitHub and run instance on your computer or server inside the IP range. (details coming soon)
2. [WARNING: the following method does NOT currently work since the IP address from Heroku is dynamic and changes frequently - I am trying to find a solution] 
Easier but less secure: Add the IP address of PermComparator's web host to your allowed IP range. Find the IP address of PermComparator by looking at your login history in Salesforce (Setup | Manage Users | Login History) and find the row with the failed login from PermComparator (status of "Restricted IP"). Copy the Source IP from that row and add it to your allowed range on your profile (Setup | Manage Users | Profiles | <your></your> | Login IP Ranges).
3. Easiest but least secure: Remove all IP addresses from the Login IP Ranges to allow logins from any IP. (This is NOT suggested, but could be a temporary solution if you re-enable ip ranges after making your comparisons)

Note: thanks to **@hachelopez** for finding a bug in PermComparator related to this authentication error!
<br/>Credit for above information: **@ryanbrainard** and https://github.com/ryanbrainard/forceworkbench/blob/master/index.wiki