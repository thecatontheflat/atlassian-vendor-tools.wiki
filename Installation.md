### Requirements

* php
* mysql

### Step 1 — Clone the project

    git clone git@github.com:thecatontheflat/atlassian-vendor-tools.git

### Step 2 — Install dependencies

    composer install

### Step 3 — Create DB & Schema

    app/console doctrine:database:create
    app/console doctrine:schema:update --force

### Step 4 — Change configuration if needed

    app/config/parameters.yml

### Step 5 — Run

    app/console server:run