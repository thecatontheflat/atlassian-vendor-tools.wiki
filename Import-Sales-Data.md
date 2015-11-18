# Importing Sales Data

In order to import sales data to the system, run this command:

    app/console app:import:sale --env=prod

If you want to receive notification about every new sale, run this command with the appropriate flag:

    app/console app:import:sale --new-sale-notification --env=prod

It makes sense to first import all the sales (without notifications), because the notification just checks the delta of saved sales and of the Atlassian Marketplace API

# Cron

It makes sense to configure a cronjob that periodically imports the data

For example, to run this command every 15 minutes:

    */15 * * * * /usr/bin/php /var/www/atlassian-vendor-tools/app/console app:import:license --env=prod
