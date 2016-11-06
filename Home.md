# ![Coagmento Logo](https://raw.githubusercontent.com/InfoSeeking/Coagmento/master/core/public/images/logo-small.png) Coagmento 2.0 Wiki #

## Installation ##
Please see the installation links of the respective services below. Coagmento can function with only Coagmento Core installed.

<table>
	<tr>
		<th align="left"> Coagmento Core </th>
		<td> Consists of the main Coagmento web application and API. </td>
		<td> <a href='https://github.com/InfoSeeking/Coagmento/wiki/Coagmento-Core-Installation'>See Installation Instructions</a></td>
	</tr>
	<tr>
		<th align="left"> Coagmento Realtime</th>
		<td> Enables realtime data updates and chat.</td>
		<td> <a href='https://github.com/InfoSeeking/Coagmento/wiki/Coagmento-Realtime-Installation'>See Installation Instructions</a> </td>
	</tr>
	<tr>
		<th align="left"> Coagmento Thumbnails </th>
		<td> Generates web page thumbnails.</td>
		<td> <a href='https://github.com/InfoSeeking/Coagmento/wiki/Coagmento-Thumbnail-Generator-Installation'>See Installation Instructions</a> </td>
	</tr>
	<tr>
		<th align="left"> Coagmento Docs</th>
		<td> Allows collaborative document editing (using Etherpad). </td>
		<td> <a href='https://github.com/InfoSeeking/Coagmento/wiki/Coagmento-Docs-Installation'>See Installation Instructions</a></td>
	</tr>
</table>


## Roadmap
Coagmento is under active development, below lists features that are planned and scheduled, as well as features that are planned but not currently scheduled.

### Planned for the end of Fall 2016 semester
#### Firefox Extension
- Track copy-paste data
- Track tab usage (current tab, switching, opening/closing)
- Save SERP results

#### Support for basic study specific features
- Add support to have components be turned on and off
- Add project stages
- Add survey generator
- Add project timers

#### Coagmento Core
- Update to Laravel 5.3
- Simplify, comment, and unit test remaining code
- Consider dropping Backbone for simpler front-end code, remove any unnecessary Laravel abstractions (e.g. dependency injection for core services) for simplicity
- Add simple server check to ensure installation works

### Planned but not scheduled
#### Coagmento Core
- Make chat a floating pop-up like Facebook chat

#### Coagmento Realtime
- Add authentication
