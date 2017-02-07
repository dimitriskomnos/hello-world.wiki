![co2mpas_banner](https://cloud.githubusercontent.com/assets/501585/20363048/09b0c724-ac3e-11e6-81b4-bc49d12e6aa1.png)

## This _CO<sub>2</sub>MPAS_ release contains few model changes; software updates; and the [random sampler (**_DICE_**) application](https://co2mpas.io/glossary.html#term-dice-report):
With **STAMP** release additional features are introduced:

- The **_DICE_** . This application reads the _CO<sub>2</sub>MPAS_  output dice report, securely sends it to a time-stamp server, and decodes the random (1/10 cases) answer as _Need to undergo a pyshical test_ or _Accept CO2MPAS results_.  

- Enhanced **desktop GUI** to launch _CO<sub>2</sub>MPAS_ to perform the random sampling for TA.

- The **Declaration mode:** Input template & demo files include now the `family-id`, required for _Type Approval mode, _command (TA)_.

Additionally, changes in the model have led to:

- Improve the prediction of the `electric model`([#281](https://github.com/JRCSTU/co2mpas/issues/281), [#329](https://github.com/JRCSTU/co2mpas/issues/329)) and `clutch model` [(#330)](https://github.com/JRCSTU/co2mpas/issues/330) of CO<sub>2</sub>MPAS. 

- Enable an option to use more than one `final_drive_ratios` for dual/variable clutch vehicles [(#342)](https://github.com/JRCSTU/co2mpas/issues/342).

- Enhance the input file by providing additional check for `has_torque_converter = True` and `gear_box_type = manual`[(#325)](https://github.com/JRCSTU/co2mpas/issues/325). 
 

Results validated against real vehicles, are described in the [this release's validation report](http://jrcstu.github.io/co2mpas/v1.5.x/validation_real_cases.html); together with the classic validation report for computer simulated [manual transmission vehicles](http://jrcstu.github.io/co2mpas/v1.5.x/validation_manual_cases.html) and [automatic transmission vehicles](http://jrcstu.github.io/co2mpas/v1.5.x/validation_automatic_cases.html).

Software updates resulted to:
- _enhancements of the output and dice reports have been made_, while there are very few _backward-compatible changes in the Input files_.
- Refined plotting of the _plot_workflow_ for faster navigation on _CO<sub>2</sub>MPAS_ model.
- the _CO<sub>2</sub>MPAS_ glossary has been completely revised and it has migrated to the main [webpage](https://co2mpas.io/glossary.html) following _ReStructured_ Text format.

A detailed account of the work performed on this release can be found in [CHANGES-1.5.X.](https://co2mpas.io/changes.html)

## All-In-One

!!! _Mind that All-In-One is the official procedure for running *CO<sub>2</sub>MPAS_ for Type Approval (TA).*

The [installations instructions](http://co2mpas.io/install.html#all-in-one-installation-under-windows) remain unchanged from the previous releases:  download and extract the 64bit archive from this link: 
https://github.com/JRCSTU/CO2MPAS-TA/releases/download/v1.5.x/co2mpas_ALLINONE-64bit-v1.5.x.7z

### Alternative installation 1: Upgrade with Internet

For those with _unhindered internet access_, and with _sufficient execution permissions for the `pip` python tool_, upgrading CO<sub>2</sub>MPAS is possible with the [usual commands](http://co2mpas.io/install.html#co2mpas-installation):

```
pip uninstall co2mpas
pip install co2mpas
```

### Alternative installation 2: Upgrade WITHOUT  Internet

For those behind firewalls or no internet connectivity, follow these steps:  
1. Use an existing _Python-3.5_ environment; that might be an older _ALLINONE_,  
   WinPython, Anaconda or Linux's standard python environment.
2. With with a "regular" browser and when connected to the Internet,
   pre-download locally and unzip the archive: 
   https://github.com/JRCSTU/CO2MPAS-TA/releases/download/v1.4.1/co2mpas_DEPENDENCIES-v1.4.1_Rally.7z
   This archive contains _CO<sub>2</sub>MPAS_ along with all its dependent packages.
3. Install _CO<sub>2</sub>MPAS_, referencing the above folder.
   Assuming that you unzipped the packages in the folder `path/to/co2mpas_packages`,
   use a console-command like this:
   
   ```
    pip install co2mpas  --no-index  -f path/to/co2mpas_packages
   ```

Kindest Regards,
&nbsp;&nbsp;&nbsp;&nbsp;_CO<sub>2</sub>MPAS-Team_
