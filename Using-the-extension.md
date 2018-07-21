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

The extension uses the Rules Engine built into Preside, 




# Roadmap

