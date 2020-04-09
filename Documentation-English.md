# Deutsche Post Direkt *ADDRESSFACTORY* for Magento® 2

The *ADDRESSFACTORY* system of Deutsche Post Direkt allows you to have your address data corrected, enriched and cleansed of duplicates by Deutsche Post Direkt. 

The module *Addressfactory* for Magento® 2 allows you to automatically analyze and correct shipping addresses in your shop system by Deutsche Post Direkt.

## Table of contents

[[_TOC_]]


## Requirements

The following requirements must be met for the smooth operation of the module.

### Magento® 2

The following Magento® 2 versions are supported:

- Open Source 2.3.0 und newer
- Commerce 2.3.0 und newer

### PHP

These PHP versions are supported:

- PHP 7.1.3 und newer

You can also find more information in these files in the module package:

- `README.md`
- `composer.json`

If in doubt: the version information in the file *composer.json* supersedes any other information.

## Hints for Using the Module

### Login Credentials

The module communicates with the service *ADDRESSFACTORY DIRECT* by Deutsche Post Direkt. To use this service, login credentials are required. You must obtain valid credentials from Deutsche Post Direkt.

More Information: https://www.deutschepost.de/en/d/deutsche-post-direkt/addressfactory.html

The module does not have a sandbox mode. Access data are required in any case.

### Installation

Install the module according to the instructions from the file *README.md* which you can find in the module package. It is very important to follow all steps exactly as shown there. Do not skip any steps.

### Uninstallation

To uninstall the module, follow the steps described in the file *README.md* from the module package.

## Configuration

The configuration in the Magento® 2 admin panel can be found here:

```
Stores → Configration → Customers → Deutsche Post Direkt
```

In this configuration section, the following settings can be made:

### General Configuration

- *Api User*: Enter the user name which you received from Deutsche Post Direkt, see [Login Credentials](#login_credentials).
- *Api Password*: Enter the password for the above user.

### *ADDRESSFACTORY DIRECT* Settings:

- *Logging*: If enabled, communication with the *ADDRESSFACTORY DIRECT* service is logged in `var/log/postdirekt_addressfactory.log`, depending on the logging level.

> Attention: Logs can contain sensitive customer data! Logging should only be activated for troubleshooting purposes. Incoming logs should be deleted regularly.

- *Log Level*: Selecting the Logging Level
- *Configuration Name*: Enter the name of the desired synchronization configuration that you have received from Deutsche Post Direkt here.
- *Mandate Name*: If you want to assign the API requests of this module to a specific client, enter the user of the client here.
- *Non-deliverable Orders*: If activated, non-deliverable orders are automatically put on hold after the address analysis.
- *Undeliverable Orders*: If activated, undeliverable orders are automatically cancelled after the address analysis.
- *Improveable Orders*: If activated, the shipping address is automatically corrected after the address analysis if possible.
- *Automatic Address Analysis*: Decide whether the analysis should only be performed manually, automatically via Cron or automatically on order placement.

> Only use the option "Analysis on order placement" if problems occur in connection with "Analysis via Cron". Please contact our [support](#technischer_support) first.

## Module Usage

The module provides a separate column *delivery status* in the orders grid in the admin panel. The possible entries are:

- Not analysed (manual analysis or no german address)
- Pending (only for "Analysis via Cron")
- Undeliverable
- Deliverable
- Possibly deliverable
- Correction recommended
- Address corrected
- Analysis failed

### The *ADDRESSFACTORY DIRECT* Infobox

The *ADDRESSFACTORY DIRECT* infobox is the central point for the functions of the *Addressfactory* module for individual orders. Navigate to the order details page to find the infobox. 

```
Sales → Orders → View
```

There you will find the *ADDRESSFACTORY DIRECT* info box under the shipping address. If an *ADDRESSFACTORY* analysis has already been performed, the results are displayed here. This includes the following elements:

First you will see a summary of the likelihood of delivery in the form of a deliverability-*score*. These are the possible *scores* and their meaning:

- *Deliverable*: The address is deliverable, the recipient is *ADDRESSFACTORY* known
- *Possibly deliverable*: The address is postal correct, but the recipient is *ADDRESSFACTORY* not known
- *Undeliverable*: The address is not correct by mail or does not exist
- *Correction recommended*: *ADDRESSFACTORY* has made significant changes at this address

Below this, you will see a list of information relevant to deliverability, if available. This data is compiled from the status keys of the *ADDRESSFACTORY* analysis. If you want to know the underlying key, hold your mouse pointer over an entry for a moment.

If available, a preview of the shipping address corrected by *ADDRESSFACTORY* is displayed below. Changes to the source address are highlighted in color. Select the button "Auto-Correct Address" if you want to include this corrected address in your Magento order.

The info box also contains further actions. Here you can:

- manually edit the shipping address
- cancel the order or
- unhold a holded order

#### Automatic Analysis

The address analysis is automatically performed on order placement. If you have activated all options in the [Configuration](#addressfactory_direct_settings), the:

- automatically corrected if possible
- set on hold if possibly deliverable (can manually unhold)
- canceled if undeliverable

If you have not activated automatic correction, put on hold or cancel, you can do this [manually](#manual_address analysis).

#### Analysis via cron

You can have the shipping addresses of all new incoming orders automatically analyzed every 5 minutes and updated according to [Configuration](#addressfactory_direct_settings).

It is recommended to keep an eye on the deliverability status to avoid an accumulation of failed analyses. 

### Manual Address Analysis

The manual address analysis can be performed individually or collectively in the admin panel (mass action).

#### Individual analysis

Navigate to the order details page to analyze the shipping address of an individual order.

```
Sales → Orders → View
```

There you will find the *ADDRESSFACTORY DIRECT* info box under the shipping address.

Click on the *Perform Deliverability Analysis* button to perform the analysis.

The result of the *ADDRESSFACTORY* analysis is then displayed in the info box. You now have the option

- to transfer a possible suggestion from *ADDRESSFACTORY* into your Magento system,
- manually edit the shipping address
- cancel the order, or
- unhold the order

#### Massaction

To analyze several purchase orders manually, navigate to the order grid, select the purchase orders to be analyzed and use the mass action *Post Direkt Adressfactory* -> *Check Deliverability* .
For *analysis and correction*, use the mass action *Postdirekt Address Factory* -> *Check and Improve Deliverability*.

## Data Protection / GDPR

The module transmitts personal customer data to the Deutsche Post Direkt *ADDRESSFACTORY DIRECT* web service to perform the address analysis. 

The transmitted data is the shipping address including first name, last name, street, house number, postal code and city.
According to the GDPR, the merchant needs the agreement from the customer to pass this data on to Deutsch Post Direkt, e.g. via the shop's terms and conditions.

You can view the privacy policy of Deutsche Post Direkt [here] (https://www.deutschepost.de/en/d/deutsche-post-direkt/deutsche-post-direkt-datenschutz.html).

## Troubleshooting

The *Deliverability Status* column in the order grid and the *Adressfactory Direct* info box on the order details page indicate when an address analysis has failed.

If you have activated logging, you can find the cause of the error in the Magento® log directory in the log file (`var/log/postdirekt_ADDRESSFACTORY.log`).

## Technical Support
If you have questions or encounter problems, please take a look at the Support Portal (FAQ) first:

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to <postdirekt.support@netresearch.de>.
