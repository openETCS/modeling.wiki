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

 **Number: Name of Architecture Block** | SRS Reference | Partner assigned for refinement | Group 
|-------|:----------------:|:---------:|:----:|
__API and Runtime System__| API, Bitwalker, §7, §8, ...| Bernd Hekele | 2
__Data Dictionary__| API | Peyman Farhangi, Bernd Hekele | 2
__Scade Integration__|__| Jakob Gärtner | 2
__Product Owner, Scenarios, User Stories__|__| Baseliyos Jacob | 2
__F1: Filter Information from ERTMS Trackside__| | High Level Function
__F1x: Build_bg_nessage_and_use_bg_as_location_reference__|__| Bernd Hekele | 2
__F1x: Check_bg_consistency__|__| Bernd Hekele | 2
__F1x: Determine_bg_encounting_data_and_use_bg_as_reference__|__| Uwe Steinke | 4
__F1x: Check_radio_data_consistency__|__| Bernd Hekele | 2
__F1x: Select_usable_information__|__| Bernd Hekele | 2
__F1x: Perform Eurobalise Decoding__|__| Uwe Steinke, Bernd Hekele | 4,2
__F2: Provide_automatic_train_protection__|__| High Level Function 
__F2x: Determine_train_location_information__|__| Uwe Steinke | 4
__F2x: Manage_reception_of_MA_information__|__| Jakob Gärtner | 2
__F2x: Manage_TSR__|__| Jakob Gärtner | 2
__F2x: Manage_Speed_Supervision_Inputs__|__| Veronique Gontier | 1
__F2x: Ensure_train_protection_in_FS_LS_OS__|__| Veronique Gontier | 1
__F2x: Manage_MA__|__| Jakob Gärtner | 2
__F2x: Determine_MRSP_for_FS_OS__|__| Veronique Gontier | 1
__F2x: Perform_FS_OS_supervision_and_related_actions__|__| Veronique Gontier| 1
__F2x: Manage_emergency_stop_messages__|__| Veronique Gontier | 1
__F2x: Manage_MA_request_for_entry_into_level_2__|__| Jakob Gärtner | 2
__F2x: compute_mode__|__| Marielle Petit Doche | 3
__F2x: compute_level__|__| Marielle Petit Doche | 3
__F2x: Manage_procedures__|__| Baseliyos Jacob, Jakob Gärtner | 2
__F2x: Display_text_messages_coming_from_trackside__|__| Valerio D´Angelo, Baseliyos Jacob | 2
__F2x: Display_geographical_position__|__| Valerio D´Angelo, Baseliyos Jacob | 2
__F2x: End_mission__|__| Valerio D´Angelo, Baseliyos Jacob | 2
__F2x: Manage_national_values__|__| Jakob Gärtner, Baseliyos Jacob | 2
__F2x: store_configuration_data__|__| Jakob Gärtner, Baseliyos Jacob | 2
__F2x: Manage_cold_movement_detection__|__| Jakob Gärtner, Baseliyos Jacob | 2
__F4: Manage_radio_session__|__| High Level Function
__F4x: Management of Radio Session Communication__|__| Uwe Steinke| 4
__F6: Perform_train_interface_and DMI_interface__|__| High Level Function
__F6x: Read_train_inputs_and_command_train and DMI_outputs__|__| Bernd Hekele | 2
__F6x: Filter_train_and_DMI_inputs__|__| Bernd Hekele | 2
__F6x: Provide_driver_interface__|__| Valerio D´Angelo | 2
*F*: Refining Alstom design document** |  | Vincent Nuhaan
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
