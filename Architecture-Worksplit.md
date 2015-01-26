# The following tasks are identified to be refined
   + Functional Decomposition
       - functional blocks
         - Traceability to the SRS is needed
       - which data is produced where
       - which data is consumed where
   + Internal Data
     - 1st level define the groups of data
     - 2n level how the data within a groups will be ordered to get the most efficient way in structuring
       - coming from
       - used form
     - 3rd level in detail      - SysML or Scade
   + SysML representation needs to be updated

Worksplit according to SRS (§): 

 **Number:Name of Architecture Block** | SRS Reference | Partner assigned for refinement | Group 
---------: | ----------------------: | --------------------: | ------------------
** API and Runtime System**| API, Bitwalker, §7, §8, ...| Bernd Hekele | 2
**Data Dictionary** | API | Peyman Farhangi, Bernd Hekele | 2
**Scade Integration** |__| Jakob Gärtner | 2
**Product Owner, Scenarios, User Stories** |__| Baseliyos Jacob | 2
**F1: Filter Information from ERTMS Trackside**| | High Level Function
**F1x: Build_bg_nessage_and_use_bg_as_location_reference**|__| Bernd Hekele | 2
**F1x: Check_bg_consistency**|__| Bernd Hekele | 2
**F1x: Determine_bg_encounting_data_and_use_bg_as_reference**|__| Uwe Steinke | 4
**F1x: Check_radio_data_consistency**|__| Bernd Hekele | 2
**F1x: Select_usable_information**|__| Bernd Hekele | 2
**F1x: Perform Eurobalise Decoding**|__| Uwe Steinke, Bernd Hekele | 4,2

**F2: Provide_automatic_train_protection **|__| High Level Function 
**F2x: Determine_train_location_information **|__| Uwe Steinke | 4
**F2x: Manage_reception_of_MA_information **|__| Jakob Gärtner | 2
**F2x: Manage_TSR **|__| Jakob Gärtner | 2
**F2x: Manage_Speed_Supervision_Inputs **|__| Veronique Gontier | 1
**F2x: Ensure_train_protection_in_FS_LS_OS **|__| Veronique Gontier | 1
**F2x: Manage_MA**|__| Jakob Gärtner | 2
**F2x: Determine_MRSP_for_FS_OS**|__| Veronique Gontier | 1
**F2x: Perform_FS_OS_supervision_and_related_actions**|__| Veronique Gontier| 1
**F2x: Manage_emergency_stop_messages **|__| Veronique Gontier | 1
**F2x: Manage_MA_request_for_entry_into_level_2**|__| Jakob Gärtner | 2
**F2x: compute_mode **|__| Marielle Petit Doche | 3
**F2x: compute_level **|__| Marielle Petit Doche | 3
**F2x: Manage_procedures **|__| Baseliyos Jacob, Jakob Gärtner | 2
**F2x: Display_text_messages_coming_from_trackside **|__| Valerio D´Angelo, Baseliyos Jacob | 2
**F2x: Display_geographical_position **|__| Valerio D´Angelo, Baseliyos Jacob | 2
**F2x: End_mission **|__| Valerio D´Angelo, Baseliyos Jacob | 2
**F2x: Manage_national_values **|__| Jakob Gärtner, Baseliyos Jacob | 2
**F2x: store_configuration_data **|__| Jakob Gärtner, Baseliyos Jacob | 2
**F2x: Manage_cold_movement_detection**|__| Jakob Gärtner, Baseliyos Jacob | 2
**F2x: Manage_cold_movement_detection**|__| Jakob Gärtner, Baseliyos Jacob | 2
**F2x: Manage_cold_movement_detection**|__| Jakob Gärtner, Baseliyos Jacob | 2
**F2x: Manage_cold_movement_detection**|__| Jakob Gärtner, Baseliyos Jacob | 2
**F4: Manage_radio_sessions **|__| High Level Function

**F4x: Management of Radio Session Communication**|__| Uwe Steinke| 4
**F6: Perform_train_interface_and DMI_interface**|__| High Level Function
**F6x: Read_train_inputs_and_command_train and DMI_outputs**|__| Bernd Hekele | 2
**F6x: Filter_train_and_DMI_inputs**|__| Bernd Hekele | 2
**F6x: Provide_driver_interface **|__| Valerio D´Angelo | 2




**F*:** | update SysML representation based on the changes | SQS requested
**F*:** | change numbering of functional blocks to [Semantic Versioning](http://semver.org/) | Baseliyos Jacob
**F*:** | consistency of document | Marc Behrens
**F*: Train Positioning** | | Feedback to architecture coming from upcoming verification closing session in Brunswick 



All paragraphs written in _italics_ are still to be evaluated for
 - relevance
 - covering
Once the paragraphs are evaluated, the italics are replaced by normal font






F* - new functional Block

**F*: Refining Alstom design document** |  | Vincent Nuhaan
**F*: Link of Architecture In-/Output to API** |  | Bernd Hekele
**F*:** | update SysML representation based on the changes | SQS requested
**F*:** | change numbering of functional blocks to [Semantic Versioning](http://semver.org/) | Baseliyos Jacob
**F*:** | consistency of document | Marc Behrens
**F*: Train Positioning** | | Feedback to architecture coming from upcoming verification closing session in Brunswick 



All paragraphs written in _italics_ are still to be evaluated for
 - relevance
 - covering
Once the paragraphs are evaluated, the italics are replaced by normal font






F* - new functional Block