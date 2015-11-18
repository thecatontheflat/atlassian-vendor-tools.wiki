# Importing License Data

In order to import license data to the system, run this command:

    app/console app:import:license --env=prod

It makes sense to configure a cronjob that periodically imports the data

For example, to run this command every 15 minutes:

    */15 * * * * /usr/bin/php /var/www/marketplace-crm/app/console app:import:license --env=prod
