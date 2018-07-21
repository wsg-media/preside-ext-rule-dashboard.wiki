# Installing and configuring

This extension relies on the [Pixl8 Preside Admin Dashboard extension](https://github.com/pixl8/preside-ext-admin-dashboards), so you'll need to install this as well.

Just download/clone both extensions and add them into you extensions folder in your website. There are a few objects that need to be created, so Preside will create/execute the required SQL.

## Scheduled task
To get the extension running, you'll need to create a scheduled task in your site. If you've not created any in your application before, then take a look at the [Preside documentation on how to create scheduled tasks](https://docs.preside.org/devguides/taskmanager/predefinedtasks.html)

Below is an example of what you need to do, this is set to run every 15 minutes. The collectData method can optionally record all the actions it does into the logger, so you can use this to debug rules which don't seem to be firing.

`component {
    property name="dashboardService" inject="dashboardService";

	/**
	 * Executes the dashboard data collector
	 *
	 * @priority         13
	 * @schedule         0 *\/15 * * * *
	 * @timeout          120
	 * @displayName      Dashboard data collector
	 * @displayGroup     dashboard
	 * @exclusivityGroup dashboard
	 */
	public boolean function dashboardCollector( event, rc, prc, logger ) {
		return dashboardService.collectData( logger=arguments.logger ?: NullValue() );
	}
}`


# How to use

The extension uses the Rules Engine built into Preside, so any rules you want to see the stats over time for, you'd best create in the usual manor first.

![](https://www.wsg-media.com/uploads/assets/uploaded/a9d235c6-9592-4b52-ad74aa59462c498d.jpg)

In the preside admin, click on the _dashboard_ link on the left side bar, then click on the _configure rules_ button on the right.

![](https://www.wsg-media.com/uploads/assets/uploaded/4f768da6-3d3c-47c4-99def209ef1ab1ee.jpg)

For each rule you want to report on, create a new _dashboard rule_, and select the rule and also when you want to calculate the stats for. You'll typically want to set the cron job to run once a day e.g. _0 0 11 1/1 * ?_ will be 11am daily.

![](https://www.wsg-media.com/uploads/assets/uploaded/2ab8a021-9328-4634-b4e26bcc025fc0dd.jpg)

Go back to the main dashboard, then edit one of the dashboard panels shown via clicking on the respective cog icon. Select any dashboard rules setup in the previous step (you can have multiple per panel), the pick graph style etc

![](https://www.wsg-media.com/uploads/assets/uploaded/5cc919e3-82a7-448b-b74e8e600af143fe.png)

That's it, happy days

# Roadmap

* At the moment the admin dashboard extension only supports having once instance of the same widget per page. 
* Configure number of widgets being displayed.
* Optionally be able to record the users/object id's who qualify for the rule, rather than just the counts
* Graph on user/object property breakdown, rather than just stats over time
* Alerts on conditions, e.g. if you are monitoring registered users and non-activated users and more than 50% of non-activated users don't activate on a day, then raise admin alert.
