simplify your approach to database change, accelerate the database deployment process
- Treating database code like app code

# Problems
- 57% of all application changes require a corresponding database change. all of these changes are typically reviewed by experienced database administrators (DBAs) to ensure that the database changes won’t affect the app’s performance, security, or integration of data.
  - Developers understandably get frustrated because the code they wrote a few weeks ago is still in review. 
- SQL is not a developer favorite (consistently making [StackOverflow’s Most Dreaded list](https://insights.stackoverflow.com/survey/2019#technology))
# Solutions
- Provisioning data for application testing
  - always latest production (real) with automatically masked data.
  - tool: https://www.delphix.com/
- Data persistence in continuous deployment(CD)
- 