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

 **Number:Name of Architecture Block** | SRS Reference | Partner assigned for refinement | Group | Group Lead:
---------: | ----------------------: | --------------------: | -------------------: | ...........:
** Runtime System**| API, Bitwalker, §7, §8, ...| Bernd Hekele | 1 | Bernd Hekele
**F1: Process Information from ERTMS Trackside**| | Bernd Hekele
**F21: Receive Eurobalise Messages**|_§ 3.4, § 3.6, § 3.16, § 3.17, § 4.8_| Bernd Hekele
**NEW F21*: Filtering:**| _§4.8.4 & §4.8.7_ |   Baseliyos Jacob
**NEW F211: Check Message consistency Euroradio** | | 
**F22: Receive Euroradio Messages**|_§ 3.4, § 3.6, § 3.16, § 4.8_| Bernd Hekele
**NEW F221: Check Message consistency Eurobalise** | | 
**F23: Manage Eurobalise Messages**|_§ 3.4, § 3.6, § 3.16_|
**F24: Manage Cnx and Dncx Euroradio**|_§ 3.5, § 3.15.1, § 5.15_|
**F25: Send Euroradio Messages**|_§ 3.4, § 3.16_|
**F3 Train Location**|_§ 3.6.4, § 3.6.5, 3.6.6_|
**F4 Train Supervising in ERTMS Modus**| |
**F41: Manage Level ERTMS/ETCS**|_§ 5.1, § 3.6.5_ | Marielle Petit-Doche
**F42: Manage Modus ERTMS/ETCS**|_§ 4, § 3.6.5, § 3.15.4, § 5.5, § 5.6, § 5.7, § 5.9, § 5.11, § 5.13_ | Marielle Petit-Doche
**F43: Train Speed supervision**|_§ 3.7, § 3.8, § 3.10, § 3.11, § 3.12, § 3.13, § 5.7, § 5.8, § 5.9, *, Braking Curves_ | Jakob Gärtner
**F44: Train Movement supervision**|_§ 3.14_| Jakob Gärtner
**F45: Train position supervision**|_§ 3.6.5, §4.4.8, § 4.4.11_| Jakob Gärtner
**F*: Build MRSP and list of targets:**| §3.13.7, §3.13.8  | Jan Welvaarts
**F46: Data storage**|_(§ 4.3), § 3.18_|
**F47: Dialog with the driver**|_§ 5.4, § 3.12.3_ |
**F48: Manage brake control**|_§ 3.14.1_|
**F49: Manage Train Control**|_§ 3.12.1, FFFIS TIU_|
**F5 Exchange output**| | Bernd Hekele
**NEW F*: Internal Data Representation** | | Jan Welvaarts
**NEW F*: Building Location Based Data** | | Jan Welvaarts
 | other tasks: |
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