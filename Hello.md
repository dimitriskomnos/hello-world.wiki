![co2mpas_banner](https://cloud.githubusercontent.com/assets/501585/20363048/09b0c724-ac3e-11e6-81b4-bc49d12e6aa1.png)

## This _CO<sub>2</sub>MPAS_ release contains few model changes; software updates; and the [random sampler (**_DICE_**) application](https://co2mpas.io/glossary.html#term-dice-report):
With **STAMP** release additional features are introduced:

- The **_DICE_:** An application that reads the _CO<sub>2</sub>MPAS_  output dice report, securely sends it to a time-stamp server, and decodes the random (1/10 cases) answer as _Need to undergo a pyshical test_ or _Accept CO2MPAS results_.  
- The **Declaration mode:** Input template & demo files include now the `vehicle_family_id`, required for _Type Approval mode, _command (TA)_.

Additionally, changes in the model have led to:

- Improve the prediction of the `electric model` and `clutch model`, enable an option to use more than one `final_drive_ratios` for dual/variable clutch vehicles and enhance the input file by providing additional check for `has_torque_converter = True` and `gear_box_type = manual`.   
The overall changes make _CO<sub>2</sub>MPAS_ model become slower by a factor of _40/32_.
 
Results validated against real vehicles, are described in the [this release's validation report](http://jrcstu.github.io/co2mpas/v1.5.x/validation_real_cases.html); together with the classic validation report for computer simulated [manual transmission vehicles](http://jrcstu.github.io/co2mpas/v1.5.x/validation_manual_cases.html) and [automatic transmission vehicles](http://jrcstu.github.io/co2mpas/v1.5.x/validation_automatic_cases.html).

Software updates resulted to:
- Refined plotting of the _plot_workflow_ for faster navigation on _CO<sub>2</sub>MPAS_ model.
- the _CO<sub>2</sub>MPAS_ glossary has been completely revised and it has migrated to the main [webpage](https://co2mpas.io/glossary.html) following _ReStructured_ Text format, while Links from the Input template are rediring there.

A detailed account of the work performed on this release can be found in [CHANGES-1.5.X.](https://co2mpas.io/changes.html)

## All-In-One

!!! _Mind that All-In-One is the official procedure for running *CO<sub>2</sub>MPAS_ for Type Approval (TA).*

The [installations instructions](http://co2mpas.io/install.html#all-in-one-installation-under-windows) have moderate changes:  download and extract the 64bit archive from this link: 
https://github.com/JRCSTU/CO2MPAS-TA/releases/download/v1.5.x/co2mpas_ALLINONE-64bit-v1.5.x.7z, and read the `README.txt` placed inside the archive. 

### Alternative installation 1: Upgrade with Internet

_There is no possibility of Upgrading WITHOUT  Internet_

### Alternative installation 2: Upgrade WITHOUT  Internet

_There is no possibility of Upgrading WITHOUT  Internet_


Kindest Regards,
&nbsp;&nbsp;&nbsp;&nbsp;_CO<sub>2</sub>MPAS-Team_
