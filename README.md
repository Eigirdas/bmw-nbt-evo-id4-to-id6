\# BMW NBT Evo ID4 to ID6 Light



An independent, community-driven project documenting the conversion of BMW NBT Evo ID4 head units to ID5 and ID6 Light, including native wireless Apple CarPlay, fullscreen CarPlay, firmware recovery and iDrive customisations.



The goal is to provide a reproducible conversion procedure, simplify firmware preparation, document hardware compatibility, explain common failures and collect tested solutions from the BMW community.



This project was created after successfully converting an original 2 GB NBT Evo ID4 head unit installed in a 2016 BMW F31.



\## Project Status



\*\*Work in progress — initial conversion successfully completed.\*\*



\### Successfully tested



\- ID4 to ID5 firmware conversion

\- ID6 Light interface

\- Original APIX1 8.8-inch display

\- Native wireless Apple CarPlay

\- Fullscreen Apple CarPlay

\- Firmware recovery following a failed activation procedure

\- iDriveDeck applications

\- Custom vehicle image in the iDrive interface



\### Planned development



\- Complete step-by-step conversion guide

\- Hardware and firmware compatibility database

\- Open-source ID5/ID6 PSdZData Extractor

\- Research into coding authorisation and FSC handling

\- Support for additional firmware versions and hardware revisions



The documentation is being developed from actual programming sessions, saved diagnostic logs, original vehicle backups and successful recovery procedures.



\## Table of Contents



\- \[Tested Hardware](#tested-hardware)

\- \[Required Software](#required-software)

\- \[Required Hardware](#required-hardware)

\- \[Firmware Package](#firmware-package)

\- \[Planned ID5/ID6 PSdZData Extractor](#planned-id5id6-psdzdata-extractor)

\- \[Coding Unlock and FSC Requirements](#coding-unlock-and-fsc-requirements)

\- \[Third-Party Activation Resources](#third-party-activation-resources)

\- \[Conversion Overview](#conversion-overview)

\- \[Documentation Roadmap](#documentation-roadmap)

\- \[Known Limitations](#known-limitations)

\- \[Open Research](#open-research)

\- \[Community Contributions](#community-contributions)

\- \[Related Projects](#related-projects)

\- \[Disclaimer](#disclaimer)



\## Tested Hardware



| Parameter | Value |

|---|---|

| Vehicle | BMW F31 325d |

| Production date | March 2016 |

| Region | ECE |

| Original head unit | NBT Evo ID4 |

| RAM | 2 GB |

| HWEL | 000022E3\_001\_002\_003 |

| Original BTLD | 00001FFD\_001\_056\_001 |

| Original CAFD | 00001EF6\_006\_025\_106 |

| Shipment I-Step | F020-16-03-504 |

| Target I-Step | F020-18-03-520 |

| Target firmware | NBTevo\_N18032I |

| Target BTLD | 00001FFD\_006\_016\_002 |

| Target CAFD | 00001EF6\_006\_031\_014 |

| Display | 8.8-inch APIX1 |

| Resolution | 1280 × 480 |

| Final interface | ID6 Light |



Other hardware revisions and firmware versions may be compatible but have not yet been verified by this project.



\## Required Software



| Software | Purpose |

|---|---|

| E-Sys 3.27.1 | Firmware programming |

| E-Sys 3.40.2 | Post-flash coding |

| OpenLauncher | Readable FDL parameter mapping |

| March 2018 PSdZData | ID5 firmware programming |

| PSdZData Lite 4.57.30 | Modern coding data |

| ISTA | Diagnostics and fault verification |

| BavarianSSH | Head unit SSH access |

| OpenSSH / WSL | Optional head unit modifications |

| 7-Zip | Firmware archive extraction |



Two separate E-Sys installations were used during the successful conversion.



E-Sys 3.27.1 was used with the older programming dataset, while E-Sys 3.40.2 was used with modern PSdZData for subsequent coding.



Standard PSdZData Lite alone is not sufficient for firmware flashing.



\## Required Hardware



\- Windows laptop

\- BMW ENET cable

\- Suitable regulated automotive programming power supply

\- Reliable laptop power supply

\- Compatible NBT Evo head unit

\- Wi-Fi antenna for wireless Apple CarPlay

\- Sufficient available disk space



An ICOM interface was not required for our tested conversion.



\## Firmware Package



One of the biggest difficulties when converting an NBT Evo ID4 head unit is obtaining the correct programming dataset.



The successful conversion documented by this project used a reduced NBT Evo-specific March 2018 PSdZData package rather than a complete PSdZData installation.



\### Tested archive



| Property | Value |

|---|---|

| Filename | NBT\_EVO\_ID4\_TO\_ID5\_PSDZ.7z |

| Compressed size | Approximately 6.20 GB |

| Target I-Step | F020-18-03-520 |

| Target firmware | NBTevo\_N18032I |

| Tested E-Sys version | 3.27.1 |

| Status | Successfully tested on the hardware listed above |



\### Firmware availability



The original working programming package has been preserved for reference, research and future testing.



Public redistribution availability is pending confirmation of the applicable permissions.



Rather than relying exclusively on temporary firmware download links, this project plans to develop an open-source extraction tool capable of generating reduced NBT Evo programming datasets from existing Full PSdZData archives.



See the \[Planned ID5/ID6 PSdZData Extractor](#planned-id5id6-psdzdata-extractor) section for further information.



\### SHA256 checksum



```text

1E64B84CA02D9664F8E88DC84EF9BF6A64DF9BF002705169F8B71D1DE4BCA65E

```



The checksum identifies the specific archived programming package used as our reference.



Windows PowerShell:



```powershell

Get-FileHash -LiteralPath ".\\NBT\_EVO\_ID4\_TO\_ID5\_PSDZ.7z" -Algorithm SHA256

```



A matching checksum verifies archive integrity, not hardware compatibility.



Independently reconstructed datasets may have different archive checksums. Individual file manifests will be used to validate future extractor-generated datasets.



\### Dataset organisation



Keep the older programming dataset separate from modern PSdZData used for coding.



Example directory structure:



```text

C:\\BMW\\

&#x20;   PSdZ\_2018\\

&#x20;       psdzdata\\

&#x20;   PSdZ\_Modern\\

&#x20;       psdzdata\\

&#x20;   Vehicle\_Backups\\

```



Do not blindly merge different PSdZData versions.



The exact target SVT and TAL must be generated and verified for the individual head unit.



\## Planned ID5/ID6 PSdZData Extractor



\*\*Development status: Planned\*\*



One of the long-term objectives of this project is to simplify firmware preparation for NBT Evo conversions.



We plan to develop an open-source Python tool that allows users to generate reduced, NBT Evo-specific programming datasets from their existing Full PSdZData archives.



\### Proposed workflow



```text

Full PSdZData archive

&#x20;       |

&#x20;       v

NBT Evo PSdZData Extractor

&#x20;       |

&#x20;       +-- Identify available firmware versions

&#x20;       +-- Select target firmware

&#x20;       +-- Identify required programming files

&#x20;       +-- Resolve metadata and dependencies

&#x20;       +-- Generate verification manifest

&#x20;       |

&#x20;       v

Reduced NBT Evo programming dataset

&#x20;       |

&#x20;       v

E-Sys compatibility and availability checks

```



\### Planned features



\- Scan Full PSdZData archives without extracting the entire dataset.

\- Identify available NBT Evo firmware versions.

\- Identify relevant HWEL, BTLD, SWFL, IBAD and CAFD identifiers.

\- Resolve required programming metadata and dependencies.

\- Generate reduced E-Sys-compatible programming datasets.

\- Support multiple firmware versions and hardware revisions.

\- Generate SHA256 file manifests.

\- Report missing programming files and dependencies.

\- Provide firmware comparison functionality.

\- Provide a simple graphical interface in a future release.



\### Initial development resources



\- Successfully tested March 2018 ID5 programming dataset.

\- Full PSdZData 4.22.31 archive.

\- Original and target firmware identifiers.

\- Saved programming logs.

\- Saved SVT and TAL files.

\- Original vehicle coding backups.



The existing March 2018 programming package will serve as the reference dataset for validating the extractor.



The availability of all required historical firmware files and dependencies within Full PSdZData 4.22.31 has not yet been established.



\### Development priorities



Development will begin after the complete ID4-to-ID6 conversion guide has been published.



The initial objective is to reproduce a known working programming dataset before expanding support to additional firmware versions.



The tool will not automatically flash a head unit. Generated datasets must still undergo hardware compatibility, dependency and programming availability checks in E-Sys.



Users will supply their own legitimately obtained PSdZData.



Community contributions and additional tested firmware profiles will be welcome.



\## Coding Unlock and FSC Requirements



Firmware programming, coding authorisation and FSC feature activation are separate operations.



Successfully flashing ID5 firmware does not automatically guarantee that the head unit can be VO coded or that licensed features will be available.



During our tested conversion:



1\. The original ID4 firmware was replaced with compatible ID5 firmware.

2\. Subsequent VO coding attempts failed.

3\. A third-party activation package containing a coding fix and FSC package was obtained.

4\. Following the activation procedure, additional firmware problems were observed and recovery was necessary.

5\. The head unit was recovered and successfully coded.

6\. ID6 Light and native wireless Apple CarPlay were subsequently configured.



The exact role of each activation component has not yet been independently established.



A dedicated guide will document:



\- Coding unlock requirements

\- VO coding restrictions

\- CAFD installation

\- FSC status verification

\- Successful coding procedures

\- Observed activation problems

\- Firmware recovery



The long-term objective is to better understand these mechanisms and reduce reliance on undocumented commercial procedures.



\## Third-Party Activation Resources



Independent BMW coding communities discuss coding fixes, FSC activation and NBT Evo conversions.



Relevant communities include:



\- \[BimmerScene](https://www.bimmerscene.com/)

\- \[CarTechnology](https://cartechnology.co.uk/)

\- \[Bimmerpost](https://www.bimmerpost.com/)



\### Relevant discussions



\- \[NBT Evo ID4 to ID5 conversion discussion — CarTechnology](https://cartechnology.co.uk/showthread.php?tid=44808)

\- \[NBT Evo flashing and recovery discussion — Bimmerpost](https://f22.bimmerpost.com/forums/showthread/2175475/nbt-evo-flashing-stuck-with-blue-screen)



This project is not affiliated with, sponsored by, or commercially associated with these forums or their activation providers.



References are provided for informational and research purposes only.



We do not guarantee the reliability, compatibility or safety of third-party activation packages.



Users are responsible for obtaining appropriate authorisation and feature licences.



\## Conversion Overview



The following workflow summarises the successful conversion.



1\. Identify the original head unit hardware and software.

2\. Obtain compatible programming data.

3\. Establish coding unlock and FSC activation requirements.

4\. Back up the original FA, SVT, CAFD and available FSC data.

5\. Generate a vehicle-specific target SVT.

6\. Verify hardware identifiers and compatibility.

7\. Generate and review the TAL.

8\. Verify programming file availability.

9\. Flash the head unit firmware.

10\. Verify the installed firmware identifiers.

11\. Resolve coding authorisation and CAFD issues.

12\. Restore display compatibility.

13\. Configure ID6 Light.

14\. Activate and configure Apple CarPlay.

15\. Configure fullscreen CarPlay if required.

16\. Perform final vehicle diagnostics.



The initial firmware flash on the tested vehicle took approximately \*\*46 minutes\*\*.



ID6 Light was configured through coding after installing compatible ID5 firmware. A separate ID6 firmware flash was not required.



\## Documentation Roadmap



\### Phase 1 — Preparation



\- \[ ] Hardware identification and compatibility

\- \[ ] Obtaining compatible programming data

\- \[ ] Obtaining coding unlock and FSC activation

\- \[ ] Installing and configuring E-Sys

\- \[ ] Preparing the vehicle for programming

\- \[ ] Original vehicle backups



\### Phase 2 — Firmware Programming



\- \[ ] Preparing the ID5 programming dataset

\- \[ ] Target SVT generation

\- \[ ] Hardware identifier verification

\- \[ ] TAL generation

\- \[ ] TAL processing and firmware flashing

\- \[ ] Post-flash firmware verification



\### Phase 3 — Coding and Activation



\- \[ ] Coding unlock and VO coding

\- \[ ] CAFD installation

\- \[ ] APIX1 display compatibility

\- \[ ] ID6 Light configuration

\- \[ ] FSC status verification

\- \[ ] Native wireless Apple CarPlay

\- \[ ] Fullscreen Apple CarPlay



\### Phase 4 — Recovery and Diagnostics



\- \[ ] Failed activation recovery

\- \[ ] Unknown firmware identifiers

\- \[ ] NO SIGNAL display recovery

\- \[ ] CAFD coding failures

\- \[ ] Final ISTA diagnostics



\### Phase 5 — Optional Customisations



\- \[ ] iDriveDeck applications

\- \[ ] Custom vehicle image

\- \[ ] Additional iDrive customisations



\### Phase 6 — PSdZData Extractor



\- \[ ] Analyse the successfully tested March 2018 dataset

\- \[ ] Generate reference file and checksum manifests

\- \[ ] Analyse Full PSdZData archive structure

\- \[ ] Identify firmware and metadata dependencies

\- \[ ] Develop Python extraction tool

\- \[ ] Validate generated datasets in E-Sys

\- \[ ] Add additional ID5/ID6 firmware profiles

\- \[ ] Develop graphical user interface

\- \[ ] Publish extractor documentation



\### Phase 7 — Community Research



\- \[ ] Hardware compatibility matrix

\- \[ ] Firmware compatibility matrix

\- \[ ] Newer firmware testing

\- \[ ] Long-term stability reports

\- \[ ] Open-source tools and research findings



\## Known Limitations



The tested head unit has 2 GB of RAM.



Newer firmware versions may introduce stability or performance issues on this hardware. Long-term stability has not yet been established.



The original APIX1 display works, but the tested vehicle retains the following diagnostic fault:



```text

B7F8CA - CID version not compatible

```



Compatibility with other head unit hardware revisions, firmware versions and displays must be verified individually.



The tested configuration was primarily intended for Apple CarPlay. Full validation of every original navigation and connected-service feature has not been performed.



The proposed PSdZData Extractor is not yet available.



\## Open Research



We welcome independent research into NBT Evo hardware, firmware, diagnostics and coding.



Areas of interest include:



\- Coding authorisation and VO coding restrictions

\- FSC validation and certificate handling

\- Firmware compatibility across hardware revisions

\- Differences between ID4, ID5 and ID6

\- Display compatibility

\- Firmware recovery mechanisms

\- PSdZData structure and programming dependencies

\- Open-source diagnostic and coding tools

\- Stability of newer firmware on 2 GB head units



Our objective is to develop reproducible, independently verifiable methods and improve the community's understanding of these systems.



Anonymised diagnostic data, firmware identifiers, checksums and technical observations may be made available to support legitimate research.



Researchers interested in collaborating can open a GitHub issue or submit a pull request.



Private vehicle identifiers, activation credentials and sensitive vehicle backups will not be published without appropriate authorisation.



\## Community Contributions



Contributions are welcome.



This project is not intended to be limited to a single vehicle or firmware version.



We are particularly interested in:



\- Successfully tested hardware revisions

\- Compatible newer firmware versions

\- Alternative SVT and TAL generation methods

\- Stability reports from 2 GB head units

\- Display compatibility solutions

\- Recovery procedures

\- Reproducible coding methods

\- PSdZData extraction and dependency resolution

\- Open-source tools

\- Corrections and improvements to the documentation



\### Reporting a conversion



When reporting a successful or unsuccessful conversion, please include:



| Information | Description |

|---|---|

| Vehicle | Model and production date |

| Original head unit | ID4 hardware revision |

| RAM | Head unit memory capacity |

| HWEL | Original hardware identifier |

| BTLD | Original and target versions |

| SWFL | Original and target versions |

| Firmware | Original and target firmware |

| Display | Size, resolution and APIX generation |

| Software | E-Sys and PSdZData versions |

| Flash duration | Approximate programming time |

| Result | Successful, partial or failed |

| Remaining faults | Relevant diagnostic trouble codes |

| Stability | Reboots, crashes or other issues |



Please remove VINs, private activation codes and personal information from screenshots and diagnostic logs.



Both successful and unsuccessful conversion reports are valuable.



\### Contributing to the project



\- Open an issue to report a conversion result or technical problem.

\- Submit a pull request to improve the documentation.

\- Share verified firmware compatibility information.

\- Contribute to the planned PSdZData Extractor.

\- Document unsuccessful experiments and recovery procedures.



The objective is to build a reliable knowledge base that benefits the entire NBT Evo community.



\## Related Projects



The following independent community projects may be useful for NBT Evo research and customisation:



| Project | Area |

|---|---|

| \[NBT Evo CarPlay Advanced](https://github.com/st1ng/nbtevo-carplay-advanced) | CarPlay customisation |

| \[NBT Evo Reversing](https://github.com/vandelayautollc/nbt-evo-reversing) | Firmware research |

| \[NBT Evo Toolkit](https://github.com/vandelayautollc/nbt-evo-toolkit) | NBT Evo utilities |

| \[nbtcode / evocode](https://github.com/FreZZZeR/evocode) | Coding research |

| \[ID6 Apps](https://github.com/inotbarnacle/ID6\_apps\_prerelease) | iDrive applications |

| \[Max Screen NBT](https://github.com/kdrcoding/max-screen-nbt) | Display customisation |



Their inclusion does not imply that every tool has been tested or is required for the conversion.



Always verify compatibility before modifying a head unit.



\## Disclaimer



This is an independent community project and is not affiliated with BMW AG or any commercial coding or activation provider.



Firmware programming can permanently damage a head unit if performed incorrectly.



Always verify hardware compatibility, maintain stable power and preserve original vehicle backups.



The documentation describes observations from specific tested hardware and software configurations. Results may differ on other vehicles.



This repository does not directly distribute proprietary BMW firmware, commercial activation packages or private vehicle credentials.



The planned PSdZData Extractor is intended to process firmware data supplied by the user.



BMW, BMW iDrive, NBT Evo, Apple CarPlay and other referenced names and trademarks belong to their respective owners. They are used solely for identification, compatibility information, technical documentation and research purposes. Their use does not imply affiliation, sponsorship, authorisation or endorsement.



All modifications are performed at your own risk.



