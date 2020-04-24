## Licensing
In order for our GitHub examples to be compliant with both Software Quality and Legal requirements for open source examples, an Open Source/Zlib licensing has been adopted for the “as-is” use of resources made available in the IoT GitHub repository. This standard text license must be included at the top of any code made available in the IoT GitHub repository. In addition to the license in project files, "README.md" markdown files should be located at the highest applicable directory level which applies to the most examples, and include the licensing information, along with the intended software quality/maintenance and and dependencies (last SDK version with which projects were build-tested). Subsequent updates to source code will then only need to modify this "README.md" instead each individual child source file.

#### Zlib
    /***************************************************************************//**
    * @file
    * @brief A generic Zlib template header.
    *******************************************************************************
    * # License
    * <b>Copyright 2019 Silicon Laboratories Inc. www.silabs.com</b>
    *******************************************************************************
    *
    * SPDX-License-Identifier: Zlib
    *
    * The licensor of this software is Silicon Laboratories Inc.
    *
    * This software is provided 'as-is', without any express or implied
    * warranty. In no event will the authors be held liable for any damages
    * arising from the use of this software.
    *
    * Permission is granted to anyone to use this software for any purpose,
    * including commercial applications, and to alter it and redistribute it
    * freely, subject to the following restrictions:
    *
    * 1. The origin of this software must not be misrepresented; you must not
    *    claim that you wrote the original software. If you use this software
    *    in a product, an acknowledgment in the product documentation would be
    *    appreciated but is not required.
    * 2. Altered source versions must be plainly marked as such, and must not be
    *    misrepresented as being the original software.
    * 3. This notice may not be removed or altered from any source distribution.
    *
    ******************************************************************************>/
	
## Quality Level Classifications
Software projects will have three recognized quality levels as outlined by the requirements in QS4300.

### GA (General Availability)
This software quality level is for code that is used in customer products as-is, and is expected to work properly with little to no testing on the customer's part. This software will have the following disclaimer:

#### Q0 - Code Quality Comment Block
    /* ...
    *
    * GENERAL ACCEPTANCE (GA) QUALITY
    * This code has been tested to the highest software quality level and is suitable for direct use in production environments
    * This code is under active maintenance
    *
    ... */

#### Examples
 * wireless stacks
 * firmware libraries
 * production programming tools

#### Risk
Major. Major bugs can have a dramatic negative impact on customers. Minor bugs may be acceptable, as long as the outcome of the bug is negligible (little or no impact), is easily worked around, or can be quickly and easily fixed and published to the end product (through an OTA update, for example). 

#### Requirements
Rigorous testing to ensure no major bugs make it to the customer. Documentation should be created in accordance with QS4300 to record that procedures to guarantee this quality level are in place and have been followed. These documents will be available to a customer on request so they can trust the software is at this level of quality.

#### Maintenance Plan
In most cases, GA software should be regularly maintained, either through patches or a regular release cadence. Exceptions must be noted and clearly communicated to customers.

### Evaluation
This software quality is for code that is used during the development process of the customer. It is expected to work properly, but any major issues should be discovered by the customer in their testing. This software will have the following disclaimer:

#### Q1 - Code Quality Comment Block
    /* ...
    *
    * EVALUATION QUALITY
    * This code has been minimally tested to ensure that it builds with the specified dependency versions and is suitable as a demonstration for evaluation purposes only.
    * This code will be maintained at the sole discretion of Silicon Labs.
    *
    ... */
	
#### Examples
 * Firmware example code
 * tools for programming fixed-function devices for evaluation
 * code generation tools
 
#### Risk
Medium. Major bugs should not impact the customer's end product, but may prohibit the customer from developing their product in a timely manner. Minor bugs may be acceptable, since this code should be able to be quickly fixed by the customer or provided to the customer to clear any blockages they may cause.

#### Requirements
Moderate testing to ensure that it is likely that the code has no major bugs. Documentation shall include a detailed process by which this quality level is ensured. Some QS4300 documentation may be required to record the results of this process for this quality level.

#### Maintenance Plan
Evaluation software is opportunistically maintained if customers report a problem, but is not necessarily on a regular maintenance schedule. Any deprecated evaluation software will not be maintaned and is clearly denoted as such for customers.

### Experimental
This software quality is for one-off and otherwise proof-of-concept code. It is never intended to be used in a customer product as-is and is created merely to show a proof-of-concept or similar possible capability of our products. This software will have the following disclaimer:

#### Q2 - Code Quality Comment Block
    /* ...
    *
    * EXPERIMENTAL QUALITY
    * This code has not been formally tested and is provided as-is.  It is not suitable for production environments.
    * This code will not be maintained.
    *
    ... */

### Examples
Side projects for customers to demonstrate that one of our devices has the capability to perform some function, including situations where this function may not be a common use case or be expected to exist based on the device documentation

### Risk
Minor. Major and minor bugs may exist, but should be caught by the customer when viewing this code as an example of how a particular feature may be implemented. Silicon Labs does not hold any responsibility for bugs in this software that make it into the customer's end product.

### Requirements
None.

### Maintenance Plan
Experimental software will not be maintained and will be clearly denoted as such for customers.

## References
https://confluence.silabs.com/display/GU/Public+Repos
https://confluence.silabs.com/display/IoTApps/IoT+Apps+Software+Quality

