# The information within this file is delimited by pipes "|" as there are occasionally commas in the underlying data.

Table Name|Item Type|Field Name|Field Type|Field Description|Default
ACCOUNT|Column|acct_id|integer|FK to ACCOUNT table - identifies cost account for activity|
ACCOUNT|Column|acct_seq_num|integer|Sequence number for sorting|
ACCOUNT|Column|acct_short_name|string(40)|Account code|
ACCOUNT|Column|acct_name|string(100)|Account name|
ACCOUNT|Column|parent_acct_id|integer|FK to ACCOUNT table - identifies parent in cost account hierarchy|
ACCOUNT|Column|acct_descr|blob|Account description|
ACCOUNT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ACCOUNT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ACCOUNT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ACCOUNT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ACCOUNT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ACCOUNT|Column|delete_date|date|Deleted date. Client maintained.|
ACTIVITYCODEHIERARCHY|Column|codetypeobjectid|integer||
ACTIVITYCODEHIERARCHY|Column|codetypename|string(40)||
ACTIVITYCODEHIERARCHY|Column|codetypesequencenumber|integer||
ACTIVITYCODEHIERARCHY|Column|codetypeissecure|string(1)||
ACTIVITYCODEHIERARCHY|Column|parentcodevalueobjectid|integer||
ACTIVITYCODEHIERARCHY|Column|parentcodevaluename|string(120)||
ACTIVITYCODEHIERARCHY|Column|parentcodevalueshortname|string(60)||
ACTIVITYCODEHIERARCHY|Column|parentcodevaluesequencenumber|integer||
ACTIVITYCODEHIERARCHY|Column|childcodevalueobjectid|integer||
ACTIVITYCODEHIERARCHY|Column|childcodevaluename|string(120)||
ACTIVITYCODEHIERARCHY|Column|childcodevalueshortname|string(60)||
ACTIVITYCODEHIERARCHY|Column|childcodevaluesequencenumber|integer||
ACTIVITYCODEHIERARCHY|Column|parentlevelsbelowroot|integer||
ACTIVITYCODEHIERARCHY|Column|childlevelsbelowroot|integer||
ACTIVITYCODEHIERARCHY|Column|levelsbetween|integer||
ACTIVITYCODEHIERARCHY|Column|childhaschildren|string(1)||
ACTIVITYCODEHIERARCHY|Column|fullpathname|string(4000)||
ACTIVITYCODEHIERARCHY|Column|codetypescope|string(10)||
ACTIVITYCODEHIERARCHY|Column|codetypeprojectid|integer||
ACTIVITYCODETYPESECURITY|Column|rdbmsuserid|integer||
ACTIVITYCODETYPESECURITY|Column|projectobjectid|integer||
ACTIVITYSPREAD|Column|activityobjectid|integer||
ACTIVITYSPREAD|Column|startdate|date||
ACTIVITYSPREAD|Column|enddate|date||
ACTIVITYSPREAD|Column|activitycode|string(40)||
ACTIVITYSPREAD|Column|activityname|string(120)||
ACTIVITYSPREAD|Column|wbsobjectid|integer||
ACTIVITYSPREAD|Column|projectobjectid|integer||
ACTIVITYSPREAD|Column|actuallaborunits|number||
ACTIVITYSPREAD|Column|actualnonlaborunits|number||
ACTIVITYSPREAD|Column|atcompletionlaborunits|number||
ACTIVITYSPREAD|Column|atcompletionnonlaborunits|number||
ACTIVITYSPREAD|Column|baselineactuallaborunits|number||
ACTIVITYSPREAD|Column|baselineactualnonlaborunits|number||
ACTIVITYSPREAD|Column|baselineplannedlaborunits|number||
ACTIVITYSPREAD|Column|baselineplannednonlaborunits|number||
ACTIVITYSPREAD|Column|baseline1actuallaborunits|number||
ACTIVITYSPREAD|Column|baseline1actualnonlaborunits|number||
ACTIVITYSPREAD|Column|baseline1plannedlaborunits|number||
ACTIVITYSPREAD|Column|baseline1plannednonlaborunits|number||
ACTIVITYSPREAD|Column|earnedvaluelaborunits|number||
ACTIVITYSPREAD|Column|estimateatcompletionlaborunits|number||
ACTIVITYSPREAD|Column|estimatetocompletelaborunits|number||
ACTIVITYSPREAD|Column|plannedlaborunits|number||
ACTIVITYSPREAD|Column|plannednonlaborunits|number||
ACTIVITYSPREAD|Column|plannedvaluelaborunits|number||
ACTIVITYSPREAD|Column|remaininglaborunits|number||
ACTIVITYSPREAD|Column|remaininglatelaborunits|number||
ACTIVITYSPREAD|Column|remaininglatenonlaborunits|number||
ACTIVITYSPREAD|Column|remainingnonlaborunits|number||
ACTIVITYSPREAD|Column|actualcost|number||
ACTIVITYSPREAD|Column|actualexpensecost|number||
ACTIVITYSPREAD|Column|actuallaborcost|number||
ACTIVITYSPREAD|Column|actualmaterialcost|number||
ACTIVITYSPREAD|Column|actualnonlaborcost|number||
ACTIVITYSPREAD|Column|actualtotalcost|number||
ACTIVITYSPREAD|Column|atcompletionexpensecost|number||
ACTIVITYSPREAD|Column|atcompletionlaborcost|number||
ACTIVITYSPREAD|Column|atcompletionmaterialcost|number||
ACTIVITYSPREAD|Column|atcompletionnonlaborcost|number||
ACTIVITYSPREAD|Column|atcompletiontotalcost|number||
ACTIVITYSPREAD|Column|baselineplannedexpensecost|number||
ACTIVITYSPREAD|Column|baselineplannedlaborcost|number||
ACTIVITYSPREAD|Column|baselineplannedmaterialcost|number||
ACTIVITYSPREAD|Column|baselineplannednonlaborcost|number||
ACTIVITYSPREAD|Column|baselineplannedtotalcost|number||
ACTIVITYSPREAD|Column|baselineactualexpensecost|number||
ACTIVITYSPREAD|Column|baselineactuallaborcost|number||
ACTIVITYSPREAD|Column|baselineactualmaterialcost|number||
ACTIVITYSPREAD|Column|baselineactualnonlaborcost|number||
ACTIVITYSPREAD|Column|baselineactualtotalcost|number||
ACTIVITYSPREAD|Column|baseline1actualexpensecost|number||
ACTIVITYSPREAD|Column|baseline1actuallaborcost|number||
ACTIVITYSPREAD|Column|baseline1actualmaterialcost|number||
ACTIVITYSPREAD|Column|baseline1actualnonlaborcost|number||
ACTIVITYSPREAD|Column|baseline1actualtotalcost|number||
ACTIVITYSPREAD|Column|baseline1plannedexpensecost|number||
ACTIVITYSPREAD|Column|baseline1plannedlaborcost|number||
ACTIVITYSPREAD|Column|baseline1plannedmaterialcost|number||
ACTIVITYSPREAD|Column|baseline1plannednonlaborcost|number||
ACTIVITYSPREAD|Column|baseline1plannedtotalcost|number||
ACTIVITYSPREAD|Column|earnedvaluecost|number||
ACTIVITYSPREAD|Column|estimateatcompletioncost|number||
ACTIVITYSPREAD|Column|estimatetocompletecost|number||
ACTIVITYSPREAD|Column|plannedexpensecost|number||
ACTIVITYSPREAD|Column|plannedlaborcost|number||
ACTIVITYSPREAD|Column|plannedmaterialcost|number||
ACTIVITYSPREAD|Column|plannednonlaborcost|number||
ACTIVITYSPREAD|Column|plannedtotalcost|number||
ACTIVITYSPREAD|Column|plannedvaluecost|number||
ACTIVITYSPREAD|Column|remainingexpensecost|number||
ACTIVITYSPREAD|Column|remaininglaborcost|number||
ACTIVITYSPREAD|Column|remaininglateexpensecost|number||
ACTIVITYSPREAD|Column|remaininglatelaborcost|number||
ACTIVITYSPREAD|Column|remaininglatematerialcost|number||
ACTIVITYSPREAD|Column|remaininglatenonlaborcost|number||
ACTIVITYSPREAD|Column|remaininglatetotalcost|number||
ACTIVITYSPREAD|Column|remainingmaterialcost|number||
ACTIVITYSPREAD|Column|remainingnonlaborcost|number||
ACTIVITYSPREAD|Column|remainingtotalcost|number||
ACTIVITYSPREAD|Column|update_date|date||
ACTVCODE|Column|actv_code_id|integer|FK to ACTVCODE table - identifies the activity code value|
ACTVCODE|Column|actv_code_type_id|integer|FK to ACTVTYPE table - identifies the activity code type|
ACTVCODE|Column|seq_num|integer|Sequence number for sorting|
ACTVCODE|Column|short_name|string(60)|Activity code value|
ACTVCODE|Column|parent_actv_code_id|integer|FK to ACTVCODE table - identifies parent in activity code hierarchy|
ACTVCODE|Column|actv_code_name|string(120)|Activity code description|
ACTVCODE|Column|color|string(6)|Color for Activity code|
ACTVCODE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ACTVCODE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ACTVCODE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ACTVCODE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ACTVCODE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ACTVCODE|Column|delete_date|date|Deleted date. Client maintained.|
ACTVTYPE|Column|actv_code_id|integer||
ACTVTYPE|Column|codetypename|string(255)||
ACTVTYPE|Column|issecurecode|string(1)||
ACTVTYPE|Column|projectobjectid|integer||
ACTVTYPE|Column|codetypescope|string(24)||
ACTVTYPE|Column|create_date|date||
ACTVTYPE|Column|update_date|date||
ACTVTYPE|Column|actv_code_type_id|integer|FK to ACTVTYPE table - identifies the activity code type|
ACTVTYPE|Column|actv_short_len|integer|Max length of activity code value|
ACTVTYPE|Column|seq_num|integer|Sequence number for sorting|
ACTVTYPE|Column|actv_code_type|string(40)|Activity code name|
ACTVTYPE|Column|actv_code_type_scope|string(10)|Activity Code Type Type|
ACTVTYPE|Column|proj_id|integer|FK to PROJECT table - identifies the project|
ACTVTYPE|Column|super_flag|string(1)|Indicates that this activity code type is a super code|
ACTVTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ACTVTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ACTVTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ACTVTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ACTVTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ACTVTYPE|Column|delete_date|date|Deleted date. Client maintained.|
AC_PROJRSRCROLELIST|Column|proj_id|integer|Tracking proj_id for post publication process|
AC_PROJRSRCROLELIST|Column|rsrc_id|string(30)|FK referencing Existing resource id of Resource table|
AC_PROJRSRCROLELIST|Column|role_id|string(30)|FK referencing Existing role id of Role table|
ADDTASKPROC|Column|proc_id|integer|PK|
ADDTASKPROC|Column|transaction_id|integer|Unique ID|
ADDTASKPROC|Column|task_id|integer|FK to TASK table - identifies the task|
ADDTASKPROC|Column|status_code|string(20)|Status Code|
ADDTASKPROC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
ADDTASKPROC|Column|complete_pct|double(22,2)|Percent complete|
ADDTASKPROC|Column|proc_name|string(120)|Step name|
ADDTASKPROC|Column|proc_wt|double(22,2)||
ADDTASKPROC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ADDTASKPROC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ADDTASKPROC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ADDTASKPROC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ADDTASKPROC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ADDTASKPROC|Column|delete_date|date|Deleted date. Client maintained.|
ADDTASKPROCX|Column|transaction_id|integer||
ADDTASKPROCX|Column|proc_id|integer|FK to TASKPROC table - identifies the task|
ADDTASKPROCX|Column|changedate|date||
ADDTASKPROCX|Column|create_date|date|sysdate|
ADDTASKPROCX|Column|update_date|date|sysdate|
ADDTRSRC|Column|addtrsrc_id|integer|Unique ID|
ADDTRSRC|Column|taskrsrc_id|integer|Refered Task resource assignment id|
ADDTRSRC|Column|transaction_id|integer|Transaction Identifier per transaction|
ADDTRSRC|Column|task_id|integer|Identifies the task of TASK table|
ADDTRSRC|Column|status_code|string(20)|Resource type Labor, Equipment, or Material Default "Approved"|
ADDTRSRC|Column|proj_id|integer|Identifies the project of PROJECT table|
ADDTRSRC|Column|rsrc_id|integer|Identifies the resource of RSRC table|
ADDTRSRC|Column|act_start_date|date|Actual start|
ADDTRSRC|Column|act_end_date|date|Actual finish|
ADDTRSRC|Column|act_reg_qty|double(22,6)|Actual regular units (hours)|
ADDTRSRC|Column|remain_qty|double(22,6)|Count of units for remaining work (hours)|
ADDTRSRC|Column|remain_drtn|double(22,6)|Count of units for remaining work (hours)|
ADDTRSRC|Column|reend_date|date|Remaining finish|
ADDTRSRC|Column|assignment_is_read|string(10)|Add the assignment or not. Default "false"|
ADDTRSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ADDTRSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ADDTRSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ADDTRSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ADDTRSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ADDTRSRC|Column|delete_date|date|Deleted date. Client maintained.|
ADMIN_CONFIG|Column|config_name|string(255)|Name of the configuration file the BRE is using|
ADMIN_CONFIG|Column|config_type|string(10)|would either contain PS or BRE for Presentation config. file **OR** BRE config file, respectively|
ADMIN_CONFIG|Column|factory_version|string(10)|Primavera default settings version number. Referred to as the 'Factory Defaults' in the XML config file.|
ADMIN_CONFIG|Column|last_change_date|date|Timestamp of last change date|sysdate
ADMIN_CONFIG|Column|config_value|string(255)|String value for config entry.|
ADMIN_CONFIG|Column|config_data|blob|Storage for the xml config file|
ADMIN_CONFIG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ADMIN_CONFIG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ADMIN_CONFIG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ADMIN_CONFIG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ADMIN_CONFIG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ADMIN_CONFIG|Column|delete_date|date|Deleted date. Client maintained.|
ALERT|Column|alert_id|integer|Unique ID|
ALERT|Column|user_id|integer|FK to users|
ALERT|Column|alert_type|string(56)|Type Of Alert|
ALERT|Column|action_key|string(56)|Action Key|
ALERT|Column|alert_status|string(56)|Alert Status|
ALERT|Column|alert_date|date|Date Alert triggered|
ALERT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ALERT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ALERT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ALERT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ALERT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ALERT|Column|delete_date|date|Deleted date. Client maintained.|
ALERTPARAM|Column|alert_id|integer|alert id|
ALERTPARAM|Column|setting_id|integer|setting id|
ALERTPARAM|Column|setting_name|string(128)|setting name|
ALERTPARAM|Column|setting_value|string(4000)|setting value|
ALERTPARAM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ALERTPARAM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ALERTPARAM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ALERTPARAM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ALERTPARAM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ALERTPARAM|Column|delete_date|date|Deleted date. Client maintained.|
ANNOUNCEMENT|Column|announcement_id|integer|Identifies the announcment|
ANNOUNCEMENT|Column|announcement_title|string(255)|Title for announcements|
ANNOUNCEMENT|Column|announcement_message|blob|Announcement messages|
ANNOUNCEMENT|Column|announce_cloud_id|integer|Identifies the announcment for cloud|
ANNOUNCEMENT|Column|status_code|string(10)|Indicates whether the announcement is live, expired or deleted|
ANNOUNCEMENT|Column|start_date|date|Start date of the announcment|
ANNOUNCEMENT|Column|end_date|date|End date of the announcment|
ANNOUNCEMENT|Column|create_date|date|Refresh audit field of date record created. Trigger maintained.|
ANNOUNCEMENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ANNOUNCEMENT|Column|create_user|string(40)|Refresh audit field for user that created the record. Trigger maintained.|
ANNOUNCEMENT|Column|update_user|string(40)|Refresh audit field of last user updated. Trigger maintained.|
ANNOUNCEMENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ANNOUNCEMENT|Column|delete_date|date|Delete date. Client maintained.|
ANNOUNCEMENT_USER|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
ANNOUNCEMENT_USER|Column|announcement_id|integer|FK to ANNOUNCEMENT table - identifies user who created the announcement|
ANNOUNCEMENT_USER|Column|status_code|string(1)|Indicates whether the announcement is read or unread|U'
ANNOUNCEMENT_USER|Column|read_date|date|Last read date by user|
ANNOUNCEMENT_USER|Column|create_date|date|Refresh audit field of date record created. Trigger maintained.|
ANNOUNCEMENT_USER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ANNOUNCEMENT_USER|Column|create_user|string(40)|Refresh audit field for user that created the record. Trigger maintained.|
ANNOUNCEMENT_USER|Column|update_user|string(40)|Refresh audit field of last user updated. Trigger maintained.|
ANNOUNCEMENT_USER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ANNOUNCEMENT_USER|Column|delete_date|date|Delete date. Client maintained.|
ARBITER_COUNTER|Column|arb_id|bigint|Id generated based on rsrcroleasgnmentspread publication job sumitted date|
ARBITER_COUNTER|Column|sub_date|date|same to rsrcroleasgnmentspread publication job sumitted date|
ARBITER_COUNTER|Column|proj_id|integer|tracking proj_id for post publication process|
ARBITER_COUNTER|Column|core_complete_flag|string(1)|rsrcroleasgnmentspread core compete step indecator|
ASGNMNTACAT|Column|taskrsrc_id|integer|FK to TASKRSRC table - identifies the assignment|
ASGNMNTACAT|Column|asgnmnt_catg_type_id|integer|FK to ASGNMNTCATTYPE table - identifies the assignment code type|
ASGNMNTACAT|Column|asgnmnt_catg_id|integer|FK to ASGNMNTCATVAL table - identifies the assignment code value|
ASGNMNTACAT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
ASGNMNTACAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ASGNMNTACAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ASGNMNTACAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ASGNMNTACAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ASGNMNTACAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ASGNMNTACAT|Column|delete_date|date|Deleted date. Client maintained.|
ASGNMNTACATX|Column|taskrsrc_id|integer||
ASGNMNTACATX|Column|asgnmnt_catg_type_id|integer||
ASGNMNTACATX|Column|asgnmntcodedescription|string(255)||
ASGNMNTACATX|Column|asgnmntcodetypename|string(255)||
ASGNMNTACATX|Column|asgnmntcodevalue|string(255)||
ASGNMNTACATX|Column|asgnmntid|string(255)||
ASGNMNTACATX|Column|asgnmntname|string(255)||
ASGNMNTACATX|Column|issecurecode|string(1)||
ASGNMNTACATX|Column|create_date|date|sysdate|
ASGNMNTACATX|Column|update_date|date|sysdate|
ASGNMNTCATTYPE|Column|asgnmnt_catg_type_id|integer|FK to ASGNMNTCATTYPE table - identifies the assignment code type|
ASGNMNTCATTYPE|Column|seq_num|integer|Sequence number for sorting|
ASGNMNTCATTYPE|Column|asgnmnt_catg_short_len|integer|Max length of assignment code value|
ASGNMNTCATTYPE|Column|asgnmnt_catg_type|string(60)|Assignment code type|
ASGNMNTCATTYPE|Column|super_flag|string(1)|Indicates that this assignment code type is a super code. Default-"N"|
ASGNMNTCATTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ASGNMNTCATTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ASGNMNTCATTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ASGNMNTCATTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ASGNMNTCATTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ASGNMNTCATTYPE|Column|delete_date|date|Deleted date. Client maintained.|
ASGNMNTCATVAL|Column|asgnmnt_catg_id|integer|FK to ASGNMNTCATVAL table - identifies the assignment code value|
ASGNMNTCATVAL|Column|asgnmnt_catg_type_id|integer|FK to ASGNMNTCATTYPE table - identifies the assignment code type|
ASGNMNTCATVAL|Column|seq_num|integer|Sequence number for sorting|
ASGNMNTCATVAL|Column|asgnmnt_catg_short_name|string(60)|Assignment code value|
ASGNMNTCATVAL|Column|asgnmnt_catg_name|string(100)|Assignment code description|
ASGNMNTCATVAL|Column|parent_asgnmnt_catg_id|integer|FK to ASGNMNTCATVAL table - identifies the parent assignment code value|
ASGNMNTCATVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ASGNMNTCATVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ASGNMNTCATVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ASGNMNTCATVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ASGNMNTCATVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ASGNMNTCATVAL|Column|delete_date|date|Deleted date. Client maintained.|
ASGNMNTCATVALX|Column|asgnmnt_catg_id|integer||
ASGNMNTCATVALX|Column|codetypename|string(255)||
ASGNMNTCATVALX|Column|issecurecode|string(1)||
ASGNMNTCATVALX|Column|create_date|date|sysdate|
ASGNMNTCATVALX|Column|update_date|date|sysdate|
ASSIGNMENTCODEHIERARCHY|Column||codetypeobjectid|integer|
ASSIGNMENTCODEHIERARCHY|Column|codetypename|string(60)||
ASSIGNMENTCODEHIERARCHY|Column|codetypesequencenumber|integer||
ASSIGNMENTCODEHIERARCHY|Column|codetypeissecure|string(1)||
ASSIGNMENTCODEHIERARCHY|Column|parentcodevalueobjectid|integer||
ASSIGNMENTCODEHIERARCHY|Column|parentcodevaluename|string(100)||
ASSIGNMENTCODEHIERARCHY|Column|parentcodevalueshortname|string(60)||
ASSIGNMENTCODEHIERARCHY|Column|parentcodevaluesequencenumber|integer||
ASSIGNMENTCODEHIERARCHY|Column|childcodevalueobjectid|integer||
ASSIGNMENTCODEHIERARCHY|Column|childcodevaluename|string(100)||
ASSIGNMENTCODEHIERARCHY|Column|childcodevalueshortname|string(60)||
ASSIGNMENTCODEHIERARCHY|Column|childcodevaluesequencenumber|integer||
ASSIGNMENTCODEHIERARCHY|Column|parentlevelsbelowroot|integer||
ASSIGNMENTCODEHIERARCHY|Column|childlevelsbelowroot|integer||
ASSIGNMENTCODEHIERARCHY|Column|levelsbetween|integer||
ASSIGNMENTCODEHIERARCHY|Column|childhaschildren|string(1)||
ASSIGNMENTCODEHIERARCHY|Column|fullpathname|string(4000)||
ATTR_MASTER|Column|attr_id|integer|Primary Key|
ATTR_MASTER|Column|attr_name|string(120)|Attribute Name|
ATTR_MASTER|Column|attr_type|string(120)|Attribute Type|
ATTR_MASTER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ATTR_MASTER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ATTR_MASTER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ATTR_MASTER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ATTR_MASTER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ATTR_MASTER|Column|delete_date|date|Deleted date. Client maintained.|
AUTOVUE_ATTR|Column|property_id|integer|Logicall primary key|
AUTOVUE_ATTR|Column|document_external_key|string(4000)|External key of the document assigned from surrogate key|
AUTOVUE_ATTR|Column|property_name|string(4000)|name of the property|
AUTOVUE_ATTR|Column|property_last_updated|date|last date of update of property|
AUTOVUE_ATTR|Column|property_external_key|string(4000)|property of external key|
AUTOVUE_ATTR|Column|property_doc_type|string(4000)|documet type of property|
AUTOVUE_ATTR|Column|property_create_user|string(4000)|Document created by the user|
AUTOVUE_ATTR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
AUTOVUE_ATTR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
AUTOVUE_ATTR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
AUTOVUE_ATTR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
AUTOVUE_ATTR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
AUTOVUE_ATTR|Column|delete_date|date|Deleted date. Client maintained.|
BASETYPE|Column|base_type_id|integer|FK to BASETYPE table - identifies the baseline type if this is a baseline project - else null|
BASETYPE|Column|base_type_seq_num|integer|Sequence number for sorting|
BASETYPE|Column|base_type|string(40)|Baseline type|
BASETYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
BASETYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
BASETYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
BASETYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
BASETYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
BASETYPE|Column|delete_date|date|Deleted date. Client maintained.|
BGPLOG|Column|log_time|date|Log time-Default: "sysdate"|
BGPLOG|Column|source|string(255)|Source value for Log|
BGPLOG|Column|type|string(255)|Type of log entry|
BGPLOG|Column|description|string(4000)|Description of log entry|
BRE_REGISTRY|Column|bre_registry_id|string(50)|Unique internal ID taken from BRE GUID - uniquely ID's a BRE|
BRE_REGISTRY|Column|ip_address|string(30)|IP address of the BRE server|
BRE_REGISTRY|Column|start_time|date|Timestamp of BRE start-up|
BRE_REGISTRY|Column|last_time|date|Timestamp of last BRE keepalive ping|
BRE_REGISTRY|Column|status_code|character|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
BRE_REGISTRY|Column|torched_time|date|Time at which the BRE was torched|
BRE_REGISTRY|Column|config_name|string(30)|Name of the configuration file the BRE is using|
BRE_REGISTRY|Column|config_changed_flag|character|Indicator if the config file gets changed and BRE needs to update it's profile|
BRE_REGISTRY|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
BRE_REGISTRY|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
BRE_REGISTRY|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
BRE_REGISTRY|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
BRE_REGISTRY|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
BRE_REGISTRY|Column|delete_date|date|Deleted date. Client maintained.|
BUDGCHNG|Column|budg_chng_id|integer|Unique internal ID|
BUDGCHNG|Column|proj_id|integer|FK to PROJECT table - identifies the project|
BUDGCHNG|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
BUDGCHNG|Column|chng_date|date|Date of budget change entry|
BUDGCHNG|Column|chng_short_name|string(32)|Change Number|
BUDGCHNG|Column|chng_cost|double(22,6)|Amount|
BUDGCHNG|Column|chng_by_name|string(255)|Person responsible for change|
BUDGCHNG|Column|status_code|string(30)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
BUDGCHNG|Column|chng_descr|string(130)|Descriptive reason for budget change request|
BUDGCHNG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
BUDGCHNG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
BUDGCHNG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
BUDGCHNG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
BUDGCHNG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
BUDGCHNG|Column|delete_date|date|Deleted date. Client maintained.|
BUDGCHNGX|Column|budg_chng_id|integer||
BUDGCHNGX|Column|epsid|string(255)||
BUDGCHNGX|Column|epsname|string(255)||
BUDGCHNGX|Column|projectid|string(255)||
BUDGCHNGX|Column|wbscode|string(255)||
BUDGCHNGX|Column|wbsname|string(255)||
BUDGCHNGX|Column|create_date|date|sysdate|
BUDGCHNGX|Column|update_date|date|sysdate|
CALENDAR|Column|clndr_id|integer|FK to CALENDAR table - identifies the activity calendar|
CALENDAR|Column|default_flag|string(1)|ID's default curves which cannot be edited by users|
CALENDAR|Column|rsrc_private|string(1)|Flag showing whether a resource calender is private|
CALENDAR|Column|clndr_name|string(255)|Calendar name|
CALENDAR|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CALENDAR|Column|base_clndr_id|integer|FK to CALENDAR table - identifies the base calendar changes are derived from|
CALENDAR|Column|last_chng_date|date|Date of last changes to activities within WBS; acts as a timestamp indicating summaries should be recomputed|
CALENDAR|Column|clndr_type|string(16)|Type of calendar - base, project, or resource|
CALENDAR|Column|clndr_data|blob|Text string containing exceptions from weekly defaults|
CALENDAR|Column|day_hr_cnt|double(22,2)|Count of hours per day for converting displayed time/duration units|
CALENDAR|Column|week_hr_cnt|double(22,2)|Count of hours per week for converting displayed time/duration units|
CALENDAR|Column|year_hr_cnt|double(22,2)|Count of hours per year for converting displayed time/duration units|
CALENDAR|Column|month_hr_cnt|double(22,2)|Count of hours per month for converting displayed time/duration units|
CALENDAR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CALENDAR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CALENDAR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CALENDAR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CALENDAR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CALENDAR|Column|delete_date|date|Deleted date. Client maintained.|
CALENDARX|Column|clndr_id|integer||
CALENDARX|Column|daydate|date||
CALENDARX|Column|weekdaynumber|integer||
CALENDARX|Column|workdayflag|string(1)||
CALENDARX|Column|totalworkhours|double(13,2)||
CALENDARX|Column|workhoursbyhalfhour|string(48)||
CALENDARX|Column|workdaystarttime|date||
CALENDARX|Column|workdayfinishtime|date||
CALENDARX|Column|create_date|date|sysdate|
CALENDARX|Column|update_date|date|sysdate|
CBS|Column|cbs_id|integer|Unique ID|
CBS|Column|cbs_code|string(120)|Stores CBS code in the format sent by Unifier|
CBS|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CBS|Column|parent_cbs_id|integer|Stores objet id of parent cbs object|
CBS|Column|description|string(4000)|Description of CBS Code|
CBS|Column|status|string(20)|Status of CBS|
CBS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CBS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CBS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CBS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CBS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CBS|Column|delete_date|date|Deleted date. Client maintained.|
CHGHEAD|Column|transaction_id|integer|Unique ID|
CHGHEAD|Column|transaction_date|date|Transaction date|
CHGHEAD|Column|request_user_name|string(255)|Username requesting this change|
CHGHEAD|Column|request_user_id|integer|User Id requesting this change (not constrained on database)|
CHGHEAD|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|sysdate
CHGHEAD|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|SYSTEM'
CHGHEAD|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|sysdate
CHGHEAD|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|SYSTEM'
CHGHEAD|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGHEAD|Column|delete_date|date|Deleted date. Client maintained.|
CHGTASK|Column|transaction_id|integer|Unique ID|
CHGTASK|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTASK|Column|status_code|string(20)|Status Code|TS_Pending'
CHGTASK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CHGTASK|Column|new_act_start_date|date|New Actual start|
CHGTASK|Column|ovr_act_start_date|date|Override Actual start|
CHGTASK|Column|new_act_end_date|date|New Actual finish|
CHGTASK|Column|ovr_act_end_date|date|Override Actual finish|
CHGTASK|Column|new_remain_drtn|double(22,6)|New remaining duration|
CHGTASK|Column|ovr_remain_drtn|double(22,6)|Override remaining duration|
CHGTASK|Column|new_complete_pct|double(22,2)|Override percent complete|
CHGTASK|Column|ovr_complete_pct|double(22,2)|override percent complete|
CHGTASK|Column|ovr_act_work_qty|double(22,6)|Override Actual labor units|
CHGTASK|Column|new_act_work_qty|double(22,6)|New Actual labor units|
CHGTASK|Column|new_act_equip_qty|double(22,6)|New non-labor units|
CHGTASK|Column|ovr_act_equip_qty|double(22,6)|Override nonlabor units|
CHGTASK|Column|ovr_remain_work_qty|double(22,6)|Override remaining labor units|
CHGTASK|Column|new_remain_work_qty|double(22,6)|New remaining labor units|
CHGTASK|Column|new_remain_equip_qty|double(22,6)|New remaining non-labor units|
CHGTASK|Column|ovr_remain_equip_qty|double(22,6)|Override remaining nonlabor units|
CHGTASK|Column|new_exp_end_date|date|New expected end date|
CHGTASK|Column|ovr_exp_end_date|date|Override expected end date|
CHGTASK|Column|approval_date|date|Approval date|
CHGTASK|Column|approval_user_name|string(255)|Username approving this change|
CHGTASK|Column|approval_user_id|integer|User Id approving this change (not constrained on database)|
CHGTASK|Column|held_date|date|Populated when approver holds an update in Review Status Updates|
CHGTASK|Column|rejected_by|string(255)|Populated when the reviewer rejects|
CHGTASK|Column|resubmitted_by|string(255)|Populated when the reviewer resubmits|
CHGTASK|Column|rejected_date|date|Rejected date|
CHGTASK|Column|resubmitted_date|date|Resubmitted date|
CHGTASK|Column|all_data|blob|To store update history in blob|
CHGTASK|Column|new_suspend_date|date|New suspend date|
CHGTASK|Column|ovr_suspend_date|date|suspend date|
CHGTASK|Column|new_resume_date|date|New Resume date|
CHGTASK|Column|ovr_resume_date|date|Resume date|
CHGTASK|Column|offset_val|string(3000)|To maintain fields with null value|
CHGTASK|Column|new_cstr_date|date|New Primary constraint date from team member|
CHGTASK|Column|ovr_cstr_date|date|Overrided Primary constraint date from team member|
CHGTASK|Column|new_cstr_type|string(12)|New Primary constraint type from team member|
CHGTASK|Column|ovr_cstr_type|string(12)|Overrided Primary constraint type from team member|
CHGTASK|Column|last_approved_date|date|last approved date for project|
CHGTASK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGTASK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGTASK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGTASK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGTASK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGTASK|Column|delete_date|date|Deleted date. Client maintained.|
CHGTASKACTV|Column|transaction_id|integer|Unique ID|
CHGTASKACTV|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTASKACTV|Column|status_code|string(20)|Status Code|TS_Pending'
CHGTASKACTV|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CHGTASKACTV|Column|actv_code_type_id|integer|FK to ACTVTYPE table - identifies the activity code type|
CHGTASKACTV|Column|ovr_actv_code_id|integer|Overide activity code id|
CHGTASKACTV|Column|new_actv_code_id|integer|Activity code id|
CHGTASKACTV|Column|approval_date|date|Approval date|
CHGTASKACTV|Column|approval_user_name|string(255)|Username approving this change|
CHGTASKACTV|Column|approval_user_id|integer|User Id approving this change (not constrained on database)|
CHGTASKACTV|Column|held_date|date|Populated when approver holds an update in Review Status Updates|
CHGTASKACTV|Column|rejected_by|string(255)|Populated when the reviewer rejects|
CHGTASKACTV|Column|resubmitted_by|string(255)|Populated when the reviewer resubmits|
CHGTASKACTV|Column|rejected_date|date|Rejected date|
CHGTASKACTV|Column|resubmitted_date|date|Resubmitted date|
CHGTASKACTV|Column|all_data|blob|To store update history in blob|
CHGTASKACTV|Column|offset|integer|To maintain fields with null value|
CHGTASKACTV|Column|last_approved_date|date|last approved date for project|
CHGTASKACTV|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGTASKACTV|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGTASKACTV|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGTASKACTV|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGTASKACTV|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGTASKACTV|Column|delete_date|date|Deleted date. Client maintained.|
CHGTASKACTVX|Column|transaction_id|integer||
CHGTASKACTVX|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTASKACTVX|Column|changedate|date||
CHGTASKACTVX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGTASKACTVX|Column|create_date|date||sysdate
CHGTASKACTVX|Column|update_date|date||sysdate
CHGTASKMEMO|Column|transaction_id|integer|Unique ID|
CHGTASKMEMO|Column|memo_id|integer|FK to TASKMEMO table - identifies the task memo|
CHGTASKMEMO|Column|task_id|integer|FK to TASK table - identifies the acitivity|
CHGTASKMEMO|Column|status_code|string(20)|Status Code|TS_Pending'
CHGTASKMEMO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGTASKMEMO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGTASKMEMO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGTASKMEMO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGTASKMEMO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGTASKMEMO|Column|delete_date|date|Deleted date. Client maintained.|
CHGTASKMEMOX|Column|transaction_id|integer||
CHGTASKMEMOX|Column|memo_id|integer|FK to TASKMEMO table - identifies the task memo|
CHGTASKMEMOX|Column|changedate|date||
CHGTASKMEMOX|Column|requestusername|string(255)|Username requesting this change|
CHGTASKMEMOX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGTASKMEMOX|Column|create_date|date||sysdate
CHGTASKMEMOX|Column|update_date|date||sysdate
CHGTASKPROC|Column|transaction_id|integer|Unique ID|
CHGTASKPROC|Column|proc_id|integer|FK to TASKPROC table - identifies the task|
CHGTASKPROC|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTASKPROC|Column|status_code|string(20)|Status Code|TS_Pending'
CHGTASKPROC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CHGTASKPROC|Column|new_complete_pct|double(22,2)|Percent complete|
CHGTASKPROC|Column|ovr_complete_pct|double(22,2)|override percent complete|
CHGTASKPROC|Column|approval_date|date|Approval date|
CHGTASKPROC|Column|approval_user_name|string(255)|Username approving this change|
CHGTASKPROC|Column|approval_user_id|integer|User Id approving this change (not constrained on database)|
CHGTASKPROC|Column|held_date|date|Populated when approver holds an update in Review Status Updates|
CHGTASKPROC|Column|proc_name|string(120)|Step name|
CHGTASKPROC|Column|ovr_proc_name|string(120)|Overide Step name|
CHGTASKPROC|Column|rejected_by|string(255)|Populated when the reviewer rejects|
CHGTASKPROC|Column|resubmitted_by|string(255)|Populated when the reviewer resubmits|
CHGTASKPROC|Column|rejected_date|date|Rejected date|
CHGTASKPROC|Column|resubmitted_date|date|Resubmitted date|
CHGTASKPROC|Column|all_data|blob|To store update history in blob|
CHGTASKPROC|Column|last_approved_date|date|last approved date for project|
CHGTASKPROC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGTASKPROC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGTASKPROC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGTASKPROC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGTASKPROC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGTASKPROC|Column|delete_date|date|Deleted date. Client maintained.|
CHGTASKPROCX|Column|transaction_id|integer||
CHGTASKPROCX|Column|proc_id|integer|FK to TASKPROC table - identifies the task|
CHGTASKPROCX|Column|changedate|date||
CHGTASKPROCX|Column|requestusername|string(255)|Username requesting this change|
CHGTASKPROCX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGTASKPROCX|Column|pendingstepname|string(120)|new step name|
CHGTASKPROCX|Column|overridestepname|string(120)|override step name|
CHGTASKPROCX|Column|create_date|date||sysdate
CHGTASKPROCX|Column|update_date|date||sysdate
CHGTASKX|Column|transaction_id|integer||
CHGTASKX|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTASKX|Column|changedate|date||
CHGTASKX|Column|requestusername|string(255)|Username requesting this change|
CHGTASKX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGTASKX|Column|create_date|date||sysdate
CHGTASKX|Column|update_date|date||sysdate
CHGTRSRC|Column|transaction_id|integer|Unique ID|
CHGTRSRC|Column|taskrsrc_id|integer|Unique ID|
CHGTRSRC|Column|task_id|integer|FK to TASK table - identifies the task|
CHGTRSRC|Column|status_code|string(20)|Status Code|TS_Pending'
CHGTRSRC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CHGTRSRC|Column|new_act_start_date|date|New start date|
CHGTRSRC|Column|ovr_act_start_date|date|Override start date|
CHGTRSRC|Column|new_act_end_date|date|New end date|
CHGTRSRC|Column|ovr_act_end_date|date|Override end date|
CHGTRSRC|Column|ovr_act_reg_qty|double(22,6)|Override Actual regular units (hours)|
CHGTRSRC|Column|new_act_reg_qty|double(22,6)|New Actual regular units (hours)|
CHGTRSRC|Column|ovr_remain_qty|double(22,6)|Override count of units for remaining work (hours)|
CHGTRSRC|Column|new_remain_qty|double(22,6)|New count of units for remaining work (hours)|
CHGTRSRC|Column|new_remain_drtn|double(22,6)|New remaining duration|
CHGTRSRC|Column|ovr_remain_drtn|double(22,6)|Override remaining duration|
CHGTRSRC|Column|approval_date|date|Approval date|
CHGTRSRC|Column|approval_user_name|string(255)|Username approving this change|
CHGTRSRC|Column|approval_user_id|integer|User Id approving this change (not constrained on database)|
CHGTRSRC|Column|held_date|date|Populated when approver holds an update in Review Status Updates|
CHGTRSRC|Column|new_reend_date|date|Pending remaining finish date written to by TM apps|
CHGTRSRC|Column|ovr_reend_date|date|Override of incoming remaining finish date|
CHGTRSRC|Column|rejected_by|string(255)|Populated when the reviewer rejects|
CHGTRSRC|Column|resubmitted_by|string(255)|Populated when the reviewer resubmits|
CHGTRSRC|Column|rejected_date|date|Rejected date|
CHGTRSRC|Column|resubmitted_date|date|Resubmitted date|
CHGTRSRC|Column|all_data|blob|To store update history in blob|
CHGTRSRC|Column|last_approved_date|date|last approved date for project|
CHGTRSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGTRSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGTRSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGTRSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGTRSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGTRSRC|Column|delete_date|date|Deleted date. Client maintained.|
CHGTRSRCX|Column|transaction_id|integer||
CHGTRSRCX|Column|taskrsrc_id|integer|Unique ID|
CHGTRSRCX|Column|changedate|date||
CHGTRSRCX|Column|requestusername|string(255)|Username requesting this change|
CHGTRSRCX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGTRSRCX|Column|create_date|date||sysdate
CHGTRSRCX|Column|update_date|date||sysdate
CHGUDFVALUE|Column|transaction_id|integer|Unique ID|
CHGUDFVALUE|Column|fk_id|integer|FK to UDFVALUE table - identifies the udfvalue|
CHGUDFVALUE|Column|status_code|string(20)|Status Code|TS_Pending'
CHGUDFVALUE|Column|proj_id|integer|FK to PROJECT table - identifies the project|
CHGUDFVALUE|Column|udf_type_id|integer|FK to UDFVALUE table - identifies the udfvalue|
CHGUDFVALUE|Column|ovr_udf_text|string(255)|Overide udf text|
CHGUDFVALUE|Column|ovr_udf_number|number|override Generic numeric value|
CHGUDFVALUE|Column|ovr_udf_code_id|integer|override udf code id|
CHGUDFVALUE|Column|ovr_udf_date|date|override udf date|
CHGUDFVALUE|Column|new_udf_text|string(255)|new udf text|
CHGUDFVALUE|Column|new_udf_number|number|new Generic numeric value|
CHGUDFVALUE|Column|new_udf_code_id|integer|new udf code id|
CHGUDFVALUE|Column|new_udf_date|date|new udf date|
CHGUDFVALUE|Column|approval_date|date|Approval date|
CHGUDFVALUE|Column|approval_user_name|string(255)|Username approving this change|
CHGUDFVALUE|Column|approval_user_id|integer|User Id approving this change (not constrained on database)|
CHGUDFVALUE|Column|held_date|date|Populated when approver holds an update in Review Status Updates|
CHGUDFVALUE|Column|rejected_by|string(255)|Populated when the reviewer rejects|
CHGUDFVALUE|Column|resubmitted_by|string(255)|Populated when the reviewer resubmits|
CHGUDFVALUE|Column|rejected_date|date|Rejected date|
CHGUDFVALUE|Column|resubmitted_date|date|Resubmitted date|
CHGUDFVALUE|Column|all_data|blob|To store update history in blob|
CHGUDFVALUE|Column|offset|integer|To maintain fields with null value|
CHGUDFVALUE|Column|last_approved_date|date|last approved date for project|
CHGUDFVALUE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CHGUDFVALUE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CHGUDFVALUE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CHGUDFVALUE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CHGUDFVALUE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CHGUDFVALUE|Column|delete_date|date|Deleted date. Client maintained.|
CHGUDFVALUEX|Column|transaction_id|integer||
CHGUDFVALUEX|Column|fk_id|integer|FK to UDFVALUE table - identifies the FK ID|
CHGUDFVALUEX|Column|udf_type_id|integer|FK to UDFVALUE table - identifies the task|
CHGUDFVALUEX|Column|changedate|date||
CHGUDFVALUEX|Column|overrideudfnumber|number||
CHGUDFVALUEX|Column|pendingudfnumber|number||
CHGUDFVALUEX|Column|overrideudfinteger|number||
CHGUDFVALUEX|Column|pendingudfinteger|number||
CHGUDFVALUEX|Column|overrideudfcost|number||
CHGUDFVALUEX|Column|pendingudfcost|number||
CHGUDFVALUEX|Column|requestuserobjectid|integer|User Id requesting this change (not constrained on database)|
CHGUDFVALUEX|Column|create_date|date||sysdate
CHGUDFVALUEX|Column|update_date|date||sysdate
COSTACCOUNTHIERARCHY|Column|parentobjectid|integer||
COSTACCOUNTHIERARCHY|Column|parentsequencenumber|integer||
COSTACCOUNTHIERARCHY|Column|parentname|string(100)||
COSTACCOUNTHIERARCHY|Column|parentid|string(40)||
COSTACCOUNTHIERARCHY|Column|childobjectid|integer||
COSTACCOUNTHIERARCHY|Column|childsequencenumber|integer||
COSTACCOUNTHIERARCHY|Column|childname|string(100)||
COSTACCOUNTHIERARCHY|Column|childid|string(40)||
COSTACCOUNTHIERARCHY|Column|parentlevelsbelowroot|integer||
COSTACCOUNTHIERARCHY|Column|childlevelsbelowroot|integer||
COSTACCOUNTHIERARCHY|Column|levelsbetween|integer||
COSTACCOUNTHIERARCHY|Column|childhaschildren|string(1)||
COSTACCOUNTHIERARCHY|Column|fullpathname|string(4000)||
COSTSECURITY|Column|rdbmsuserid|integer||
COSTSECURITY|Column|projectobjectid|integer||
COSTSECURITY|Column|wholeprojectflag|character||
COSTTYPE|Column|cost_type_id|integer|FK to COSTTYPE table - identifies the expense category|
COSTTYPE|Column|seq_num|integer|Sequence number for sorting|
COSTTYPE|Column|cost_type|string(36)|Expense category|
COSTTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
COSTTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
COSTTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
COSTTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
COSTTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
COSTTYPE|Column|delete_date|date|Deleted date. Client maintained.|
CURRTYPE|Column|curr_id|integer|FK to CURRTYPE table - identifies the user's view currency|
CURRTYPE|Column|decimal_digit_cnt|integer|Number of Digits After Decimal|
CURRTYPE|Column|curr_symbol|string(6)|Currency Symbol|
CURRTYPE|Column|decimal_symbol|string(6)|Decimal Symbol|
CURRTYPE|Column|digit_group_symbol|string(6)|Digit Grouping Symbol|
CURRTYPE|Column|pos_curr_fmt_type|string(20)|Positive Currency Format|
CURRTYPE|Column|neg_curr_fmt_type|string(20)|Negative Currency Format|
CURRTYPE|Column|curr_type|string(40)|Currency - Values: US Dollars, Canadian Dollars, etc.|
CURRTYPE|Column|curr_short_name|string(6)|Currency ID - Unique currency abbreviation for each currency|
CURRTYPE|Column|group_digit_cnt|integer|Count of digits in group|3
CURRTYPE|Column|base_exch_rate|double(22,6)|Exchange rate of this currency to the base currency|
CURRTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
CURRTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
CURRTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
CURRTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
CURRTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
CURRTYPE|Column|delete_date|date|Deleted date. Client maintained.|
CURRTYPEX|Column|curr_id|integer||
CURRTYPEX|Column|isbasecurrency|string(1)||
CURRTYPEX|Column|create_date|date||sysdate
CURRTYPEX|Column|update_date|date||sysdate
DASHBOARD|Column|dashboard_id|integer|PK dashboard id|
DASHBOARD|Column|dashboard_name|string(255)|Dashboard Name|
DASHBOARD|Column|user_id|integer|FK to USERS table - identifies user who owns the dashboard|
DASHBOARD|Column|table_name|string(30)|Table Name|
DASHBOARD|Column|fk_id|integer|FK ID|
DASHBOARD|Column|lock_filter_flag|string(1)|Is the filter locked.|N'
DASHBOARD|Column|max_rows_per_portlet|integer|Number of rows to display per portlet|
DASHBOARD|Column|dashboard_layout_data|string(4000)|Order and size of portlet|
DASHBOARD|Column|portlet_settings_data|blob|Portlen settings for dashboard|
DASHBOARD|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DASHBOARD|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DASHBOARD|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DASHBOARD|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DASHBOARD|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DASHBOARD|Column|delete_date|date|Deleted date. Client maintained.|
DASHUSER|Column|dashboard_id|integer|PK and FK to dashboard TABLE|
DASHUSER|Column|user_id|integer|PK,FK to USERS table - identifies user who owns the view|
DASHUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DASHUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DASHUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DASHUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DASHUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DASHUSER|Column|delete_date|date|Deleted date. Client maintained.|
DBERRLOG|Column|log_id|integer|To identify the error log id|
DBERRLOG|Column|created_on|date|Error created date|
DBERRLOG|Column|created_by|string(3000)|Error created by the user|
DBERRLOG|Column|errorcode|integer|Error code|
DBERRLOG|Column|callstack|string(3000)|Call stack|
DBERRLOG|Column|errorstack|string(3000)|Error stack|
DBERRLOG|Column|backtrace|string(3000)|Back trace|
DBERRLOG|Column|error_info|string(3000)|Information on the error|
DELTASKPROC|Column|transaction_id|integer|Unique ID|
DELTASKPROC|Column|proc_id|integer|FK to TASKPROC table - identifies the task|
DELTASKPROC|Column|task_id|integer|FK to TASK table - identifies the task|
DELTASKPROC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
DELTASKPROC|Column|proc_name|string(120)|Step name|
DELTASKPROC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DELTASKPROC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DELTASKPROC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DELTASKPROC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DELTASKPROC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DELTASKPROC|Column|delete_date|date|Deleted date. Client maintained.|
DELTASKPROCX|Column|transaction_id|integer||
DELTASKPROCX|Column|proc_id|integer|FK to TASKPROC table - identifies the task|
DELTASKPROCX|Column|changedate|date||
DELTASKPROCX|Column|create_date|date||sysdate
DELTASKPROCX|Column|update_date|date||sysdate
DISCUSSION|Column|discussion_id|integer|PK to DISCUSSION|
DISCUSSION|Column|task_id|integer|FK to TASK table - identifies the task|
DISCUSSION|Column|discussion_value|string(4000)||
DISCUSSION|Column|discussion_date|date||
DISCUSSION|Column|user_id|integer|User id - identifies the user - not constrained|
DISCUSSION|Column|is_rejected|string(1)||
DISCUSSION|Column|rej_dis_data|blob||
DISCUSSION|Column|assignment_id|integer|assignment id|
DISCUSSION|Column|proj_id|integer|FK to PROJECT table - identifies the project|
DISCUSSION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DISCUSSION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DISCUSSION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DISCUSSION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DISCUSSION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DISCUSSION|Column|delete_date|date|Deleted date. Client maintained.|
DISCUSSION|Column|delete_user|string(255)|Refresh audit field for user that deleted the record. Trigger maintained.|
DISCUSSION_READ|Column|discussion_id|integer|FK to DISCUSSION|
DISCUSSION_READ|Column|user_id|integer|FK to USERS table - identifies the user|
DISCUSSION_READ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DISCUSSION_READ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DISCUSSION_READ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DISCUSSION_READ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DISCUSSION_READ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DISCUSSION_READ|Column|delete_date|date|Deleted date. Client maintained.|
DLTACCT|Column|session_id|integer|Session ID|
DLTACCT|Column|acct_id|integer|Cost Account ID|
DLTACTV|Column|session_id|integer|Session ID|
DLTACTV|Column|actv_code_id|integer|Activity Code ID|
DLTACTV|Column|parent_actv_code_id|integer|Parent Activity Code ID|
DLTOBS|Column|session_id|integer|Session ID|
DLTOBS|Column|obs_id|integer|OBS ID|
DLTROLE|Column|session_id|integer|Session ID|
DLTROLE|Column|role_id|integer|Role ID|
DLTRSRC|Column|session_id|integer|Session ID|
DLTRSRC|Column|rsrc_id|integer|Resource ID|
DLTRSRL|Column|session_id|integer|Session ID|
DLTRSRL|Column|rsrc_id|integer|Resource ID|
DLTRSRL|Column|role_id|integer|Role ID|
DLTUSER|Column|session_id|integer|Session ID|
DLTUSER|Column|user_id|integer|User ID|
DM_ATTR|Column|dm_attr_id|integer|Primary Key|
DM_ATTR|Column|attr_id|integer|FK Key to ATTR_MASTER|
DM_ATTR|Column|guid|string(255)|GUID|
DM_ATTR|Column|attr_value|string(120)|Attribute Value|
DM_ATTR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DM_ATTR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DM_ATTR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DM_ATTR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DM_ATTR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DM_ATTR|Column|delete_date|date|Deleted date. Client maintained.|
DOC|Column|doc_id|integer||
DOC|Column|doc_folder_id|integer||
DOC|Column|doc_uuid|string(255)||
DOC|Column|current_version|string(255)||
DOC|Column|version_label|string(255)||
DOC|Column|doc_title|string(255)||
DOC|Column|doc_type|string(255)||
DOC|Column|author_name|string(255)||
DOC|Column|file_name|string(255)||
DOC|Column|checkout_flag|string(1)||
DOC|Column|checkout_user|string(255)||
DOC|Column|doc_comment|string(4000)||
DOC|Column|doc_update_date|date||
DOC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOC|Column|delete_date|date|Deleted date. Client maintained.|
DOCCATG|Column|doc_catg_id|integer|FK to DOCCATG table - identifies the document category|
DOCCATG|Column|seq_num|integer|Sequence number for sorting|
DOCCATG|Column|doc_catg_name|string(100)|Document category name|
DOCCATG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOCCATG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOCCATG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOCCATG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOCCATG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOCCATG|Column|delete_date|date|Deleted date. Client maintained.|
DOCREVIEW|Column|doc_review_id|integer|PK to DOCREVIEW table - identifies the document review|
DOCREVIEW|Column|doc_id|integer|FK to DOCUMENT table - identifies the document|
DOCREVIEW|Column|user_id|integer|FK to USERS table - identifies the user|
DOCREVIEW|Column|review_name|string(255)|Document review title|
DOCREVIEW|Column|review_descr|string(255)|Document review description|
DOCREVIEW|Column|review_type|string(15)|Document review type|
DOCREVIEW|Column|due_date|date|Document review due date|
DOCREVIEW|Column|status|string(15)|Document review status|
DOCREVIEW|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOCREVIEW|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOCREVIEW|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOCREVIEW|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOCREVIEW|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOCREVIEW|Column|delete_date|date|Deleted date. Client maintained.|
DOCREVIEWTASK|Column|review_task_id|integer|PK to DOCREVIEWTASK table - identifies the document review task|
DOCREVIEWTASK|Column|doc_review_id|integer|FK to DOCREVIEW table - identifies the docreview|
DOCREVIEWTASK|Column|user_id|integer|FK to USERS table - identifies the user|
DOCREVIEWTASK|Column|review_date|date|Document review date|
DOCREVIEWTASK|Column|comments|string(4000)|Document review task comments|
DOCREVIEWTASK|Column|priority|integer|Document review task priority|
DOCREVIEWTASK|Column|status|string(15)|Document review task status|
DOCREVIEWTASK|Column|attachment_uuid|string(4000)|Document review task attachemtn uuid|
DOCREVIEWTASK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOCREVIEWTASK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOCREVIEWTASK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOCREVIEWTASK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOCREVIEWTASK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOCREVIEWTASK|Column|delete_date|date|Deleted date. Client maintained.|
DOCSTAT|Column|doc_status_id|integer|FK to DOCSTAT table, identifies the document status|
DOCSTAT|Column|seq_num|integer|Sequence number for sorting|
DOCSTAT|Column|doc_status_code|string(36)|Document status code|
DOCSTAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOCSTAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOCSTAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOCSTAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOCSTAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOCSTAT|Column|delete_date|date|Deleted date. Client maintained.|
DOCUMENT|Column|doc_id|integer|FK to DOCUMENT table - identifies the document|
DOCUMENT|Column|doc_seq_num|integer|Sequence number for sorting|
DOCUMENT|Column|deliv_flag|string(1)|Identifies documents which are deliverables outside the project|N'
DOCUMENT|Column|doc_name|string(120)|Document title|
DOCUMENT|Column|parent_doc_id|integer|FK to DOCUMENT table - identifies parent in document hierarchy|
DOCUMENT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
DOCUMENT|Column|doc_status_id|integer|FK to DOCSTAT table, identifies the document status|
DOCUMENT|Column|doc_catg_id|integer|FK to DOCCATG table - identifies the document category|
DOCUMENT|Column|doc_date|date|Document revision date|
DOCUMENT|Column|version_name|string(20)|Document version|1'
DOCUMENT|Column|guid|string(22)|Global unique ID|
DOCUMENT|Column|tmpl_guid|string(22)|Methodology global unique ID|
DOCUMENT|Column|doc_short_name|string(32)|Document reference number|
DOCUMENT|Column|author_name|string(255)|Document author|
DOCUMENT|Column|private_loc|string(4000)|Private location of document file on file/web server|
DOCUMENT|Column|public_loc|string(4000)|Public location of document file on file/web server|
DOCUMENT|Column|doc_content|blob|Document description/content stored as text string|
DOCUMENT|Column|rsrc_id|integer|Resource Id of the resource responsible for the document.|
DOCUMENT|Column|doc_mgmt_type|string(10)|Management type for this document.|DM_Local'
DOCUMENT|Column|external_doc_key|string(4000)|Extental key for document management system.|
DOCUMENT|Column|cr_external_doc_key|string(4000)|new Extental key for jackrabbit document management system.|
DOCUMENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOCUMENT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOCUMENT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOCUMENT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOCUMENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOCUMENT|Column|delete_date|date|Deleted date. Client maintained.|
DOCUMENTX|Column|doc_id|integer||
DOCUMENTX|Column|documentcategoryname|string(255)||
DOCUMENTX|Column|documentstatuscodename|string(255)||
DOCUMENTX|Column|projectid|string(255)||
DOCUMENTX|Column|resourceid|string(255)||
DOCUMENTX|Column|resourcename|string(255)||
DOCUMENTX|Column|create_date|date||sysdate
DOCUMENTX|Column|update_date|date||sysdate
DOCUMENT_MAPPER|Column|doc_id|integer||
DOCUMENT_MAPPER|Column|doc_name|string(255)||
DOCUMENT_MAPPER|Column|doc_type|string(255)||
DOCUMENT_MAPPER|Column|doc_size|string(255)||
DOCUMENT_MAPPER|Column|doc_external_key|string(255)||
DOCUMENT_MAPPER|Column|parent_external_key|string(255)||
DOCUMENT_MAPPER|Column|parent_version|string(255)||
DOCUMENT_MAPPER|Column|page_number|integer||
DOC_FOLDER|Column|doc_folder_id|integer||
DOC_FOLDER|Column|doc_folder_name|string(255)||
DOC_FOLDER|Column|parent_folder_id|integer||
DOC_FOLDER|Column|folder_comment|string(4000)||
DOC_FOLDER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOC_FOLDER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOC_FOLDER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOC_FOLDER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOC_FOLDER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOC_FOLDER|Column|delete_date|date|Deleted date. Client maintained.|
DOC_RECENT|Column|doc_recent_id|integer||
DOC_RECENT|Column|doc_user_id|integer||
DOC_RECENT|Column|doc_id|integer||
DOC_RECENT|Column|doc_folder_id|integer||
DOC_RECENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOC_RECENT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOC_RECENT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOC_RECENT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOC_RECENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOC_RECENT|Column|delete_date|date|Deleted date. Client maintained.|
DOC_VERSION|Column|doc_version_id|integer||
DOC_VERSION|Column|doc_id|integer||
DOC_VERSION|Column|doc_uuid|string(255)||
DOC_VERSION|Column|version|string(255)||
DOC_VERSION|Column|doc_size|integer||
DOC_VERSION|Column|version_comment|string(4000)||
DOC_VERSION|Column|doc_data|blob||
DOC_VERSION|Column|doc_scan_status|string(255)|Document Scan Status|
DOC_VERSION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
DOC_VERSION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
DOC_VERSION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
DOC_VERSION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
DOC_VERSION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
DOC_VERSION|Column|delete_date|date|Deleted date. Client maintained.|
EPSHIERARCHY|Column|parentobjectid|integer||
EPSHIERARCHY|Column|parentprojectid|integer||
EPSHIERARCHY|Column|parentsequencenumber|integer||
EPSHIERARCHY|Column|parentname|string(100)||
EPSHIERARCHY|Column|parentid|string(40)||
EPSHIERARCHY|Column|childobjectid|integer||
EPSHIERARCHY|Column|childprojectid|integer||
EPSHIERARCHY|Column|childsequencenumber|integer||
EPSHIERARCHY|Column|childname|string(100)||
EPSHIERARCHY|Column|childid|string(40)||
EPSHIERARCHY|Column|parentlevelsbelowroot|integer||
EPSHIERARCHY|Column|childlevelsbelowroot|integer||
EPSHIERARCHY|Column|levelsbetween|integer||
EPSHIERARCHY|Column|childhaschildren|string(1)||
EPSHIERARCHY|Column|fullpathname|string(4000)||
EPSHIERARCHY|Column|update_date|date|Audit field|sysdate
EPSSPREAD|Column|objectid|integer||
EPSSPREAD|Column|id|string(40)||
EPSSPREAD|Column|name|string(100)||
EPSSPREAD|Column|parentobjectid|integer||
EPSSPREAD|Column|projectobjectid|integer||
EPSSPREAD|Column|obsobjectid|integer||
EPSSPREAD|Column|obsname|string(100)||
EPSSPREAD|Column|startdate|date||
EPSSPREAD|Column|enddate|date||
EPSSPREAD|Column|actuallaborunits|double(13,6)||
EPSSPREAD|Column|actualnonlaborunits|double(13,6)||
EPSSPREAD|Column|atcompletionlaborunits|double(13,6)||
EPSSPREAD|Column|atcompletionnonlaborunits|double(13,6)||
EPSSPREAD|Column|baselineplannedlaborunits|double(13,6)||
EPSSPREAD|Column|baselineplannednonlaborunits|double(13,6)||
EPSSPREAD|Column|earnedvaluelaborunits|double(13,6)||
EPSSPREAD|Column|estimateatcompletionlaborunits|double(13,6)||
EPSSPREAD|Column|estimatetocompletelaborunits|double(13,6)||
EPSSPREAD|Column|plannedvaluelaborunits|double(13,6)||
EPSSPREAD|Column|remaininglaborunits|double(13,6)||
EPSSPREAD|Column|remainingnonlaborunits|double(13,6)||
EPSSPREAD|Column|actualcost|double(13,6)||
EPSSPREAD|Column|actualexpensecost|double(13,6)||
EPSSPREAD|Column|actuallaborcost|double(13,6)||
EPSSPREAD|Column|actualmaterialcost|double(13,6)||
EPSSPREAD|Column|actualnonlaborcost|double(13,6)||
EPSSPREAD|Column|actualtotalcost|double(13,6)||
EPSSPREAD|Column|atcompletionexpensecost|double(13,6)||
EPSSPREAD|Column|atcompletionlaborcost|double(13,6)||
EPSSPREAD|Column|atcompletionmaterialcost|double(13,6)||
EPSSPREAD|Column|atcompletionnonlaborcost|double(13,6)||
EPSSPREAD|Column|atcompletiontotalcost|double(13,6)||
EPSSPREAD|Column|baselineplannedexpensecost|double(13,6)||
EPSSPREAD|Column|baselineplannedlaborcost|double(13,6)||
EPSSPREAD|Column|baselineplannedmaterialcost|double(13,6)||
EPSSPREAD|Column|baselineplannednonlaborcost|double(13,6)||
EPSSPREAD|Column|baselineplannedtotalcost|double(13,6)||
EPSSPREAD|Column|earnedvaluecost|double(13,6)||
EPSSPREAD|Column|estimateatcompletioncost|double(13,6)||
EPSSPREAD|Column|estimatetocompletecost|double(13,6)||
EPSSPREAD|Column|plannedvaluecost|double(13,6)||
EPSSPREAD|Column|remainingexpensecost|double(13,6)||
EPSSPREAD|Column|remaininglaborcost|double(13,6)||
EPSSPREAD|Column|remainingmaterialcost|double(13,6)||
EPSSPREAD|Column|remainingnonlaborcost|double(13,6)||
EPSSPREAD|Column|remainingtotalcost|double(13,6)||
EXPPROJ|Column|proj_id|integer|PK and also FK to PROJECT table|
EXPPROJ|Column|exp_group|string(255)|Specifies the Expedition database group name|
EXPPROJ|Column|exp_proj_name|string(24)|Specifies the Expedition project name|
EXPPROJ|Column|login_supplied_flag|string(1)|Application login and password supplied in exp_user_name and exp_passwd fields|N'
EXPPROJ|Column|exp_user_name|string(255)|Optional Expedition user name|
EXPPROJ|Column|exp_passwd|string(60)|Optional Expedition password|
EXPPROJ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
EXPPROJ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
EXPPROJ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
EXPPROJ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
EXPPROJ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
EXPPROJ|Column|delete_date|date|Deleted date. Client maintained.|
EXTAPP|Column|app_id|integer|FK to EXTAPP table - identifies the external application|
EXTAPP|Column|login_supply_flag|string(1)|Application login and password supplied in app_user_name and app_passwd fields|N'
EXTAPP|Column|app_name|string(100)|The name of the application logged in|
EXTAPP|Column|app_exe_name|string(100)|Application executable name, for operating system command|
EXTAPP|Column|proj_id|integer|FK to PROJECT table - identifies the project|
EXTAPP|Column|app_user_name|string(255)|Application login user name|
EXTAPP|Column|app_passwd|string(100)|Application login password|
EXTAPP|Column|app_data_name|string(100)|Name of dataset within the data file or database|
EXTAPP|Column|app_parm_string|string(255)|Parameter string for application connection|
EXTAPP|Column|app_data_loc|string(255)|Location (full path or db alias) of application data file or database|
EXTAPP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
EXTAPP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
EXTAPP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
EXTAPP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
EXTAPP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
EXTAPP|Column|delete_date|date|Deleted date. Client maintained.|
FACTOR|Column|fact_id|integer|FK to FACTOR table - identifies the factor|
FACTOR|Column|fact_seq_num|integer|Sequence number for sorting|
FACTOR|Column|fact_type|string(20)|Factor type - function point or bottom-up complexity|
FACTOR|Column|fact_name|string(100)|Factor name|
FACTOR|Column|def_fact_val_id|integer|FK to FACTVAL table - identifies the default factor value|
FACTOR|Column|fact_descr|blob|Factor description|
FACTOR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FACTOR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FACTOR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FACTOR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FACTOR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FACTOR|Column|delete_date|date|Deleted date. Client maintained.|
FACTVAL|Column|fact_val_id|integer|Unique ID|
FACTVAL|Column|fact_id|integer|FK to FACTOR table - identifies the factor|
FACTVAL|Column|fact_value|string(24)|Factor value|
FACTVAL|Column|fact_value_descr|string(255)|Factor value description|
FACTVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FACTVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FACTVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FACTVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FACTVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FACTVAL|Column|delete_date|date|Deleted date. Client maintained.|
FILTPROP|Column|filter_id|integer|Unique ID|
FILTPROP|Column|table_name|string(16)|Name of database table where column resides|
FILTPROP|Column|filter_type|string(20)|Type of filter|
FILTPROP|Column|filter_name|string(40)|Filter name|
FILTPROP|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
FILTPROP|Column|filter_data|blob|Filter settings stored as text string|
FILTPROP|Column|rpt_id|integer|FK to RPT table - identifies the report|
FILTPROP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FILTPROP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FILTPROP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FILTPROP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FILTPROP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FILTPROP|Column|delete_date|date|Deleted date. Client maintained.|
FINDATES|Column|fin_dates_id|integer|Unique ID|
FINDATES|Column|fin_dates_name|string(60)|Name of financial period|
FINDATES|Column|start_date|date|Start of financial period|
FINDATES|Column|end_date|date|Financial period finish date|
FINDATES|Column|fintmpl_id|integer|FK to FINTMPL table - identifies financial template|1
FINDATES|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FINDATES|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FINDATES|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FINDATES|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FINDATES|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FINDATES|Column|delete_date|date|Deleted date. Client maintained.|
FINTMPL|Column|fintmpl_id|integer|Unique ID|
FINTMPL|Column|fintmpl_name|string(255)|Name of financial template|
FINTMPL|Column|default_flag|string(1)||N'
FINTMPL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FINTMPL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|NotPrmUser'
FINTMPL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FINTMPL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|NotPrmUser'
FINTMPL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FINTMPL|Column|delete_date|date|Deleted date. Client maintained.|
FORMCATG|Column|form_catg_id|integer|Primary key for FORMCATG|
FORMCATG|Column|form_catg_name|string(255)|Form Template category name|
FORMCATG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FORMCATG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FORMCATG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FORMCATG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FORMCATG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FORMCATG|Column|delete_date|date|Deleted date. Client maintained.|
FORMPROJ|Column|form_tmpl_id|integer|Primary key on FORMPROJ and FK to FORMTMPL|
FORMPROJ|Column|proj_id|integer|Primary key on FORMPROJ and FK to PROJECT|
FORMPROJ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FORMPROJ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FORMPROJ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FORMPROJ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FORMPROJ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FORMPROJ|Column|delete_date|date|Deleted date. Client maintained.|
FORMTMPL|Column|form_tmpl_id|integer|Primary key for FORMTMPL|
FORMTMPL|Column|form_tmpl_name|string(255)|Form Template name|
FORMTMPL|Column|form_tmpl_desc|string(4000)|Form Template Description|
FORMTMPL|Column|form_catg_id|integer|FK to FORMCATG|
FORMTMPL|Column|form_tmpl_data|blob|Form Template data in XML|
FORMTMPL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FORMTMPL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FORMTMPL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FORMTMPL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FORMTMPL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FORMTMPL|Column|delete_date|date|Deleted date. Client maintained.|
FUNDSRC|Column|fund_id|integer|FK to FUNDSRC table - identifies the funding source|
FUNDSRC|Column|seq_num|integer|Sequence number for sorting|
FUNDSRC|Column|fund_name|string(100)|Funding source name|
FUNDSRC|Column|parent_fund_id|integer|FK to FUNDSRC table - identifies the parent funding source hierarchy|
FUNDSRC|Column|fund_descr|blob|Description of funding source|
FUNDSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
FUNDSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
FUNDSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
FUNDSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
FUNDSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
FUNDSRC|Column|delete_date|date|Deleted date. Client maintained.|
GATEWAYDEPLOYMENT|Column|deplmnt_id|integer|Unique ID|
GATEWAYDEPLOYMENT|Column|deployment_name|string(255)|To identify p6 Deployment name|
GATEWAYDEPLOYMENT|Column|provider_id|integer|Provider_id to which deployment belongs|
GATEWAYDEPLOYMENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
GATEWAYDEPLOYMENT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
GATEWAYDEPLOYMENT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
GATEWAYDEPLOYMENT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
GATEWAYDEPLOYMENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
GATEWAYDEPLOYMENT|Column|delete_date|date|Deleted date. Client maintained.|
GATEWAYPROVIDER|Column|provider_id|integer|Provider Identity number and is primary key|
GATEWAYPROVIDER|Column|provider_name|string(255)|To identify p6 provider name|
GATEWAYPROVIDER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
GATEWAYPROVIDER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
GATEWAYPROVIDER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
GATEWAYPROVIDER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
GATEWAYPROVIDER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
GATEWAYPROVIDER|Column|delete_date|date|Deleted date. Client maintained.|
GATEWAYSYNCACTION|Column|action_id|integer|Unique ID|
GATEWAYSYNCACTION|Column|sync_type|string(25)|To identify which action type - import/export|
GATEWAYSYNCACTION|Column|sync_name|string(255)|To identify the synchronization name|
GATEWAYSYNCACTION|Column|sync_id|integer|To identify the synchronization id|
GATEWAYSYNCACTION|Column|action_name|string(255)|To identify the action name|
GATEWAYSYNCACTION|Column|deplmnt_id|integer|To identify the other src/dest deployment id to which sync_name belongs|
GATEWAYSYNCACTION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
GATEWAYSYNCACTION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
GATEWAYSYNCACTION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
GATEWAYSYNCACTION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
GATEWAYSYNCACTION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
GATEWAYSYNCACTION|Column|delete_date|date|Deleted date. Client maintained.|
GCHANGE|Column|gchange_id|integer|Unique internal ID|
GCHANGE|Column|gchange_name|string(40)|Global change name|
GCHANGE|Column|gchange_data|blob|Global change data|
GCHANGE|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
GCHANGE|Column|table_name|string(20)|Name of database table where column resides|
GCHANGE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
GCHANGE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
GCHANGE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
GCHANGE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
GCHANGE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
GCHANGE|Column|delete_date|date|Deleted date. Client maintained.|
GLOBALSECURITY|Column|rdbmsuserid|integer||
GLOBALSECURITY|Column|securecodeflag|string(1)||
GLOBALSECURITY|Column|resourcecostflag|string(1)||
GLOBALSECURITY|Column|proficiencyflag|string(1)||
GLOBALSECURITY|Column|auditdataflag|string(1)||
GREPLACE|Column|greplace_id|integer|global replace id|
GREPLACE|Column|greplace_name|string(40)|global replace name|
GREPLACE|Column|greplace_data|blob|global replace data|
GREPLACE|Column|user_id|integer|user id|
GREPLACE|Column|table_name|string(30)|table name|
GREPLACE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
GREPLACE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
GREPLACE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
GREPLACE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
GREPLACE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
GREPLACE|Column|delete_date|date|Deleted date. Client maintained.|
GREPLACE|Column|template_type|string(7)|Template type to differentiate applet and html|
GTT_CPP_COUNTS|Column|proj_id|integer|Passed proj id or base line proj id|
GTT_CPP_COUNTS|Column|key_name|string(100)|Key name describes the type of count|
GTT_CPP_COUNTS|Column|cnt|integer|keeps the count|
GTT_PKLIST|Column|integer|temp pk||
HQDATA|Column|session_id|integer|FK TO USESSION|
HQDATA|Column|context_id|integer|Sum session_id|
HQDATA|Column|fk_id|integer|link to row in root table|
HQDATA|Column|value|integer|values|
HQUERY|Column|session_id|integer|FK TO USESSION|
HQUERY|Column|context_id|integer|Sum session_id|
HQUERY|Column|fk_id|integer|Link to row in root table|
HQUERY|Column|order_value|string(4000)|order of values|
HQUERY|Column|order_ids|string(4000)|order of ids|
IMAGEDATA|Column|image_id|integer|Image ID for Images|
IMAGEDATA|Column|image_name|string(120)|Image Name|
IMAGEDATA|Column|image_data|varbinary|Image Data|
IMAGEDATA|Column|image_thumbnail|varbinary|Image Thumbnail|
IMAGEDATA|Column|image_extension|string(20)|Image Extension|png'
IMAGEDATA|Column|default_flag|string(1)|Default Flag|
IMAGEDATA|Column|image_purpose|string(50)|Image Purpose|
IMAGEDATA|Column|image_description|string(250)|Image_Description|
IMAGEDATA|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
IMAGEDATA|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
IMAGEDATA|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
IMAGEDATA|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
IMAGEDATA|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
IMAGEDATA|Column|delete_date|date|Deleted date. Client maintained.|
ISSUHIST|Column|issue_id|integer|Unique ID|
ISSUHIST|Column|proj_id|integer|FK to PROJECT table - identifies the project|
ISSUHIST|Column|issue_history|blob|Text containing the issue history|
ISSUHIST|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ISSUHIST|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ISSUHIST|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ISSUHIST|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ISSUHIST|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ISSUHIST|Column|delete_date|date|Deleted date. Client maintained.|
ITERATION|Column|iteration_id|integer|Unique ID|
ITERATION|Column|iteration_name|string(50)|Name of iteration|
ITERATION|Column|start_date|date|Start date for iteration|
ITERATION|Column|end_date|date|End date for iteration|
ITERATION|Column|termination_date|date|Termination Date|
ITERATION|Column|capacity_pct|double(22,2)|Physical percentage capacity|0
ITERATION|Column|remain_qty|double(22,6)|Remaining quantity|
ITERATION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|sysdate
ITERATION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|SYSTEM'
ITERATION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|sysdate
ITERATION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|SYSTEM'
ITERATION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ITERATION|Column|delete_date|date|Deleted date. Client maintained.|
ITERTASK|Column|iteration_id|integer|Iteration FK|
ITERTASK|Column|task_id|integer|Task FK|
ITERTASK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ITERTASK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ITERTASK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ITERTASK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ITERTASK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ITERTASK|Column|delete_date|date|Deleted date. Client maintained.|
ITERTEAM|Column|iteration_id|integer|Iteration FK|
ITERTEAM|Column|rfolio_id|integer|Role Team FK|
ITERTEAM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ITERTEAM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ITERTEAM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ITERTEAM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ITERTEAM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ITERTEAM|Column|delete_date|date|Deleted date. Client maintained.|
JOBLOG|Column|job_id|integer|PK and FK to JOBSVC|
JOBLOG|Column|job_log_data|blob|report data|
JOBLOG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
JOBLOG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
JOBLOG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
JOBLOG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
JOBLOG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
JOBLOG|Column|delete_date|date|Deleted date. Client maintained.|
JOBPROJ_LKP|Column|jobproj_lkp_id|integer|primary key|
JOBPROJ_LKP|Column|job_id|integer|Derived from JOBSVC table|
JOBPROJ_LKP|Column|proj_id|integer|Derived from PROJECT table|
JOBPROJ_LKP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
JOBPROJ_LKP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
JOBPROJ_LKP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
JOBPROJ_LKP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
JOBPROJ_LKP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
JOBPROJ_LKP|Column|delete_date|date|Deleted date. Client maintained.|
JOBRPT|Column|job_id|integer|PK andFK to JOBSVC|
JOBRPT|Column|rpt_id|integer|PK and FK to RPT|
JOBRPT|Column|table_name|string(20)|Specifies table name|
JOBRPT|Column|fk_id|integer|specifies id from table name|
JOBRPT|Column|jobrpt_data|blob|report data|
JOBRPT|Column|personal_portal_flag|string(1)|Differentiate if report will show in personal or project workspace|Y'
JOBRPT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
JOBRPT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
JOBRPT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
JOBRPT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
JOBRPT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
JOBRPT|Column|delete_date|date|Deleted date. Client maintained.|
JOBSET|Column|job_id|integer|Unique ID|
JOBSET|Column|setting_name|string(255)|Name of setting|
JOBSET|Column|setting_value|string(4000)|Actual Value Of Setting|
JOBSET|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
JOBSET|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
JOBSET|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
JOBSET|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
JOBSET|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
JOBSET|Column|delete_date|date|Deleted date. Client maintained.|
JOBSVC|Column|job_id|integer|Unique ID|
JOBSVC|Column|parent_job_id|integer|FK to Unique ID|
JOBSVC|Column|seq_num|integer|Sequence number for sorting|
JOBSVC|Column|audit_flag|string(1)|Indicates audit trail enabled.|Y'
JOBSVC|Column|job_type|string(20)|Type of job - scheduler / summarizer / consolidator / etc.|
JOBSVC|Column|job_type_key|string(255)|Logical key within this job type. This is part of unique index with job_type|
JOBSVC|Column|job_name|string(255)|Name of job - unique within the job type|
JOBSVC|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
JOBSVC|Column|last_run_date|date|Last job execution date/time|
JOBSVC|Column|status_code|string(20)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
JOBSVC|Column|recur_data|string(255)|Job execution schedule options (used to be called schedule_data)|
JOBSVC|Column|recur_type|string(20)|Recurring type (RT_ASAP, RT_RecurEnabled, RT_RecurDisabled)|
JOBSVC|Column|submitted_date|date|Submitted date of non-recurring job|
JOBSVC|Column|last_error_descr|string(255)|Last job execution error message, if any|
JOBSVC|Column|audit_file_path|string(255)|The full local path of the file to write audit trail information|
JOBSVC|Column|job_data|blob|Job detail information (ie, list of projects) stored as text string|
JOBSVC|Column|job_data_x|blob|P6 client imported document data|
JOBSVC|Column|worker_host|string(255)|Name of machine running job service|
JOBSVC|Column|repaving_update_date|date|repaving update date before changing job status from running to pending, only bear metal fun purpose|
JOBSVC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
JOBSVC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
JOBSVC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
JOBSVC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
JOBSVC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
JOBSVC|Column|delete_date|date|Deleted date. Client maintained.|
LEANTASK|Column|lean_task_id|integer|Unique ID for Lean Activities|
LEANTASK|Column|task_id|integer|FK to TASK table - identifies the task|
LEANTASK|Column|task_type|string(255)|Activity type|
LEANTASK|Column|seq_num|integer|Sequence number for sorting|
LEANTASK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
LEANTASK|Column|lean_task_name|string(120)|Indicates step has been completed|
LEANTASK|Column|lean_task_short_name|string(30)|Step name|
LEANTASK|Column|start_date|date|Mapped to Lean Task's start date|
LEANTASK|Column|use_only_work_days|string(1)|Mapped to Lean task's useOnlyWorkDays field|
LEANTASK|Column|completed_date|date|Mapped to Lean task's completed date|
LEANTASK|Column|due_date|date|Mapped to Lean task's Due Date|
LEANTASK|Column|duration|number|Mapped to Lean Task's Duration|
LEANTASK|Column|company|string(255)|Mapped to Lean Task's Company|
LEANTASK|Column|overdue|string(1)|Mapped to Lean Task's Overdue|
LEANTASK|Column|status|string(255)|Mapped to Lean Task's Status|
LEANTASK|Column|status_cmpl|string(255)|Mapped to Lean Task's Status Completion|
LEANTASK|Column|status_dts|string(255)|Mapped to Lean Task's Status Dates|
LEANTASK|Column|imp_tsk_flag|string(1)|Important task flag for Viewing less no of Task|
LEANTASK|Column|proposed_due_date|date|Proposed Due Date for Oracle Primavera Cloud -P6 Integration|
LEANTASK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
LEANTASK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
LEANTASK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
LEANTASK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
LEANTASK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
LEANTASK|Column|delete_date|date|Deleted date. Client maintained.|
LOCATION|Column|location_id|integer|Unique ID|
LOCATION|Column|location_name|string(255)|Name for this location|
LOCATION|Column|location_type|string(24)|Type of location - LT_Place,LT_Line,LT_Territory|
LOCATION|Column|address_line1|string(200)|Address line with street and street number|
LOCATION|Column|address_line2|string(200)|Address line 2 with street and street number|
LOCATION|Column|address_line3|string(200)|Address line 3 with street and street number|
LOCATION|Column|city_name|string(200)|City Name maps to GEO_ADDR:SETTLEMENT|
LOCATION|Column|municipality_name|string(200)|Municipality Name (European Only) GEO_ADDR:MUNICIPALITY|
LOCATION|Column|state_name|string(200)|State/Province/Prefecture Name GEO_ADDR:REGION|
LOCATION|Column|state_code|string(2)|State code|
LOCATION|Column|country_name|string(200)|Country Name|
LOCATION|Column|country_code|string(3)|Three character ISO Country code GEO_ADDR:COUNTRY|
LOCATION|Column|postal_code|string(20)|Postal Code|
LOCATION|Column|longitude|number|Longitude - Primary for SQL Server database|
LOCATION|Column|latitude|number|Latitude - Primary for SQL Server database|
LOCATION|Column|geo_location|geometry|SDO_GEOMETRY field|
LOCATION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
LOCATION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
LOCATION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
LOCATION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
LOCATION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
LOCATION|Column|delete_date|date|Deleted date. Client maintained.|
MEMOTYPE|Column|memo_type_id|integer|FK to MEMOTYPE table - identifies the notebook topic|
MEMOTYPE|Column|seq_num|integer|Sequence number for sorting|
MEMOTYPE|Column|eps_flag|string(1)|Indicates whether specification topic available for EPS|N'
MEMOTYPE|Column|proj_flag|string(1)|Indicates whether specification topic available for projects|N'
MEMOTYPE|Column|wbs_flag|string(1)|Indicates whether to monitor WBSs|N'
MEMOTYPE|Column|task_flag|string(1)|Indicates whether to monitor activities|N'
MEMOTYPE|Column|memo_type|string(40)|Activity specification type|
MEMOTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
MEMOTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
MEMOTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
MEMOTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
MEMOTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
MEMOTYPE|Column|delete_date|date|Deleted date. Client maintained.|
MTXSCRTYP|Column|matrix_id|integer|FK to RISKSCRMTX table - identifies the RISK SCORE MATRIX|
MTXSCRTYP|Column|scoretype_id|integer|FK to RISKSCRTYP table - identifies the RISKSCRTYP|
MTXSCRTYP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
MTXSCRTYP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
MTXSCRTYP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
MTXSCRTYP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
MTXSCRTYP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
MTXSCRTYP|Column|delete_date|date|Deleted date. Client maintained.|
NEXTKEY|Column|key_name|string(60)|Name of key (unique ID)|
NEXTKEY|Column|key_seq_num|integer|Current value of key (unique ID)|
NONWORK|Column|nonwork_type_id|integer|FK to NONWORK table - identifies the overhead code (if overhead activity)|
NONWORK|Column|seq_num|integer|Sequence number for sorting|
NONWORK|Column|nonwork_code|string(32)|Overhead code|
NONWORK|Column|nonwork_type|string(40)|Overhead type|
NONWORK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
NONWORK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
NONWORK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
NONWORK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
NONWORK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
NONWORK|Column|delete_date|date|Deleted date. Client maintained.|
NOTE|Column|note_id|integer|Note id|
NOTE|Column|table_name|string(30)|Name of table|
NOTE|Column|type_name|string(30)|Name of type|
NOTE|Column|fk_id|integer|FK id|
NOTE|Column|note_date|date|datetime|
NOTE|Column|note_value|string(4000)|note value|
NOTE|Column|user_name|string(255)|Identified user name|
NOTE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
NOTE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
NOTE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
NOTE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
NOTE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
NOTE|Column|delete_date|date|Deleted date. Client maintained.|
OBS|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
OBS|Column|seq_num|integer|Sequence number for sorting|
OBS|Column|obs_name|string(100)|OBS name|
OBS|Column|parent_obs_id|integer|FK to OBS table - identifies the parent OBS|
OBS|Column|guid|string(22)|Global unique ID|
OBS|Column|obs_descr|blob|OBS description|
OBS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
OBS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
OBS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
OBS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
OBS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
OBS|Column|delete_date|date|Deleted date. Client maintained.|
OBSPROJ|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
OBSPROJ|Column|proj_id|integer|FK to PROJECT table - identifies the project|
OBSPROJ|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PAUDIT|Column|audit_ts|ortimestamp|Timestamp for this audit record|
PAUDIT|Column|table_name|string(30)|Table name of data being audited|
PAUDIT|Column|tx_ident|string(30)|Table name of data being audited|
PAUDIT|Column|pk1|string(255)|Value of the first primary key for this table audit|
PAUDIT|Column|pk2|string(255)|Value of the second primary key for this table audit|
PAUDIT|Column|pk3|string(255)|Value of the third primary key for this table audit|
PAUDIT|Column|pk4|string(255)|Value of the forth primary key for this table audit|
PAUDIT|Column|proj_id|integer|Identifies the project|
PAUDIT|Column|oper|string(1)|Operation I=insert, U=update, D=delete|
PAUDIT|Column|prm_user_name|string(255)|Primavera username making the transaction|
PAUDIT|Column|audit_old|string(4000)|Column audit that is under 4k|
PAUDIT|Column|audit_new|string(4000)|Column audit that is under 4k|
PAUDIT|Column|audit_ext_old|blob|Extended audit information and blob auditing information|
PAUDIT|Column|audit_ext_new|blob|Extended audit information and blob auditing information|
PAUDIT|Column|logical_delete_flag|string(1)|Flag is Y if this record is a result of a logical delete|
PAUDIT|Column|rdbms_user_name|string(255)|Database user making the transaction (if available)|
PAUDIT|Column|os_user_name|string(255)|Operating system username making the transaction (if available)|
PAUDIT|Column|program|string(255)|Name of program executing the transaction (if available)|
PAUDIT|Column|host_name|string(255)|Host Name of program executing the transaction (if available)|
PAUDIT|Column|app_name|string(25)|Primavera Application Name of executing the transaction (if available)|
PAUDIT|Column|netaddress|string(64)|Net Address of executing the transaction (if available)|
PAUDITX|Column|table_name|string(30)|Table name of data being audited|
PAUDITX|Column|tab_primary_keys|string(4000)|Value of the primary key separated by colon|
PAUDITX|Column|tab_col_name|string(4000)|Database table column name|
PAUDITX|Column|old_value|string(4000)|Column old value|
PAUDITX|Column|new_value|string(4000)|Column new value|
PAUDITX|Column|proj_id|integer|Identifies the project|
PAUDITX|Column|oper|string(1)|Operation I=insert, U=update, D=delete|
PAUDITX|Column|prm_user_name|string(255)|Primavera username making the transaction|
PAUDITX|Column|host_name|string(255)|Host Name of program executing the transaction (if available)|
PAUDITX|Column|app_name|string(25)|Primavera Application Name of executing the transaction (if available)|
PAUDITX|Column|audit_ts|ortimestamp|Timestamp for this audit record|
PCATTYPE|Column|proj_catg_type_id|integer|FK to PCATTYPE table - identifies the project code type|
PCATTYPE|Column|seq_num|integer|Sequence number for sorting|
PCATTYPE|Column|proj_catg_short_len|integer|Max length of project code value|
PCATTYPE|Column|proj_catg_type|string(60)|Project code type|
PCATTYPE|Column|super_flag|string(1)|Indicates that this project code type is a super code|N'
PCATTYPE|Column|proj_catg_type_wt|double(22,2)|Indicates the weight of the project code type|0
PCATTYPE|Column|max_proj_catg_wt|double(22,2)|Stores the maximum possible weight for the code value of this code type.|0
PCATTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PCATTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PCATTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PCATTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PCATTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PCATTYPE|Column|delete_date|date|Deleted date. Client maintained.|
PCATUSER|Column|proj_catg_id|integer|FK to PCATVAL table - identifies the project code value|
PCATUSER|Column|user_id|integer|FK to PCATTYPE table - identifies the project code type|
PCATUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PCATUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PCATUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PCATUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PCATUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PCATUSER|Column|delete_date|date|Deleted date. Client maintained.|
PCATUSERX|Column|proj_catg_id|integer||
PCATUSERX|Column|user_id|integer||
PCATUSERX|Column|codetypeobjectid|integer||
PCATUSERX|Column|codevalue|string(255)||
PCATUSERX|Column|username|string(255)||
PCATUSERX|Column|create_date|date||sysdate
PCATUSERX|Column|update_date|date||sysdate
PCATVAL|Column|proj_catg_id|integer|FK to PCATVAL table - identifies the project code value|
PCATVAL|Column|proj_catg_type_id|integer|FK to PCATTYPE table - identifies the project code type|
PCATVAL|Column|seq_num|integer|Sequence number for sorting|
PCATVAL|Column|proj_catg_short_name|string(60)|Project code value|
PCATVAL|Column|parent_proj_catg_id|integer|FK to PCATVAL table - identifies the parent project code value|
PCATVAL|Column|proj_catg_name|string(100)|Project code description|
PCATVAL|Column|proj_catg_wt|double(22,2)|Indicates the weight of the project code value|0
PCATVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PCATVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PCATVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PCATVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PCATVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PCATVAL|Column|delete_date|date|Deleted date. Client maintained.|
PCATVALX|Column|proj_catg_id|integer||
PCATVALX|Column|codetypename|string(255)||
PCATVALX|Column|issecurecode|string(1)||
PCATVALX|Column|create_date|date||sysdate
PCATVALX|Column|update_date|date||sysdate
PC_KEY_XREF|Column|execution_id|integer||
PC_KEY_XREF|Column|ref_table|string(30)||
PC_KEY_XREF|Column|source_id|integer||
PC_KEY_XREF|Column|new_id|integer||
PC_KEY_XREF|Column|new_value|string(100)||
PC_PROCESS_STAT|Column|pc_process_stat_id|identity||
PC_PROCESS_STAT|Column|execution_id|integer||
PC_PROCESS_STAT|Column|process_name|string(60)||
PC_PROCESS_STAT|Column|step_name|string(60)||
PC_PROCESS_STAT|Column|status|string(10)||
PC_PROCESS_STAT|Column|start_ts|ortimestamp||
PC_PROCESS_STAT|Column|end_ts|ortimestamp||
PC_PROCESS_STAT|Column|estimated_time|double(22,6)||
PC_PROCESS_STAT|Column|actual_time|double(22,6)||
PC_PROCESS_STAT|Column|row_processed|integer||
PC_PROCESS_STAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PC_PROCESS_STAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PC_PROCESS_STAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PC_PROCESS_STAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PC_PROCESS_STAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PC_PROCESS_STAT|Column|delete_date|date|Deleted date. Client maintained.|
PFOLIO|Column|pfolio_id|integer|FK to PFOLIO table - identifies the manual project portfolio|
PFOLIO|Column|closed_proj_flag|string(1)|Indicates whether Closed projects are included|N'
PFOLIO|Column|whatif_proj_flag|string(1)|Indicates whether what-if projects are included|N'
PFOLIO|Column|pfolio_type|string(20)|Portfolio type - Manual, Auto-Maintained|
PFOLIO|Column|pfolio_name|string(40)|Portfolio name|
PFOLIO|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
PFOLIO|Column|pfolio_descr|string(255)|Portfolio description|
PFOLIO|Column|last_refresh_date|date|Last refresh date of a filtered portfolio|
PFOLIO|Column|pfolio_data|blob|Portfolio data as text string - list of projects for Manual, project filter criteria for Auto|
PFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
PFOLIOUSER|Column|pfolio_id|integer|FK to PFOLIO table - identifies the manual project portfolio|
PFOLIOUSER|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
PFOLIOUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PFOLIOUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PFOLIOUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PFOLIOUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PFOLIOUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PFOLIOUSER|Column|delete_date|date|Deleted date. Client maintained.|
PHASE|Column|phase_id|integer|FK to PHASE table - identifies the WBS code value|
PHASE|Column|seq_num|integer|Sequence number for sorting|
PHASE|Column|phase_name|string(100)|WBS code name|
PHASE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PHASE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PHASE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PHASE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PHASE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PHASE|Column|delete_date|date|Deleted date. Client maintained.|
PKXREF|Column|system_id|integer|A system or process ID used by copy/paste or other program|
PKXREF|Column|context_name|string(30)|Table, column or process defined name|
PKXREF|Column|pk1|integer|1st primary key to map to|
PKXREF|Column|pk2|integer|2nd primary key to map to|
PKXREF|Column|old_pk1|integer|1st primary key to map from|
PKXREF|Column|old_pk2|integer|2nd primary key to map from|
PKXREF|Column|old_str|string(40)|String value|
PKXREF|Column|new_str|string(40)|String value|
PKXREF|Column|add_date|date|Date risk was identified|sysdate
PLPROJREF|Column|proj_id|integer|Unique ID|
PLPROJREF|Column|ref_cnt|integer|Number of project reference from PROJECT,PROJWBS,TASK,TASKRSRC,TASKPRED|
PLPROJREF|Column|last_queued_date|date|Last time the project was queued|
POBS|Column|pobs_id|integer|Primary key for table|
POBS|Column|seq_num|integer|Sequence number for sorting|
POBS|Column|pobs_name|string(255)|POBS name|
POBS|Column|pobs_parent_id|integer|POBS parent for current record|
POBS|Column|pobs_descr|string(255)|POBS description|
POBS|Column|pobs_manager|string(255)|POBS manager|
POBS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
POBS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
POBS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
POBS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
POBS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
POBS|Column|delete_date|date|Deleted date. Client maintained.|
PREFER|Column|prefer_id|integer|Unique ID|
PREFER|Column|hr_decimal_cnt|integer|Number of decimal digits for recording hours in timesheets|
PREFER|Column|xfer_complete_day_cnt|integer|Default time window to access completed activities in Project Satellite|
PREFER|Column|xfer_notstart_day_cnt|integer|Default time window to access not-started activities in Project Satellite|
PREFER|Column|max_wbs_level_cnt|integer|Maximum number of levels allowed in the WBS tree|
PREFER|Column|max_rsrc_level_cnt|integer|Maximum number of levels allowed in the resource tree|
PREFER|Column|max_acct_level_cnt|integer|Maximum number of levels allowed in the cost account tree|
PREFER|Column|max_task_actv_type_cnt|integer|Maximum number of activity codes for a project|
PREFER|Column|future_ts_cnt|integer|The number of future timesheets Project Satellite users are allowed to access|
PREFER|Column|max_obs_level_cnt|integer|Maximum number of levels allowed in the OBS tree|
PREFER|Column|week_start_day_num|integer|Day number (1-7) which starts the week|
PREFER|Column|ts_approval_level|integer|The number of approval levels for timesheets; 0, 1, or 2|
PREFER|Column|task_code_len|integer|Maximum length allowed for the activity code|
PREFER|Column|proj_short_len|integer|Maximum length allowed for the project code|
PREFER|Column|wbs_short_len|integer|Maximum length allowed for the WBS code|
PREFER|Column|rsrc_short_len|integer|Maximum length allowed for the resource code|
PREFER|Column|acct_short_len|integer|Maximum length allowed for the cost account code|
PREFER|Column|role_short_len|integer|Maximum length allowed for the role code|
PREFER|Column|max_base_cnt|integer|Maximum number of baselines allowed for a project|
PREFER|Column|def_target_drtn_hr_cnt|double(22,2)|Default duration for new activities|
PREFER|Column|day_hr_cnt|double(22,2)|Count of hours per day for converting displayed time/duration units|
PREFER|Column|week_hr_cnt|double(22,2)|Count of hours per week for converting displayed time/duration units|
PREFER|Column|year_hr_cnt|double(22,2)|Count of hours per year for converting displayed time/duration units|
PREFER|Column|month_hr_cnt|double(22,2)|Count of hours per month for converting displayed time/duration units|
PREFER|Column|max_actv_level_cnt|integer|Maximum count of levels in activity code hierarchy|
PREFER|Column|max_eps_level_cnt|integer|Maximum count of levels in EPS hierarchy|
PREFER|Column|max_pcat_level_cnt|integer|Maximum count of levels in project code hierarchy|
PREFER|Column|max_rcat_level_cnt|integer|Maximum count of levels in resource code hierarchy|
PREFER|Column|complete_task_hrs_flag|string(1)|Identifies whether hours can be logged on completed activities|Y'
PREFER|Column|default_timesheet_flag|string(1)|Identifies whether new resources use timesheets by default|N'
PREFER|Column|future_ts_hrs_flag|string(1)|Identifies whether Project Satellite users can log hours on future timesheets|Y'
PREFER|Column|ev_fix_cost_flag|string(1)|Identifies whether project expenses are included in earned value computations|Y'
PREFER|Column|ts_daily_flag|string(1)|Identifies whether Project Satellite users enter timesheet hours daily|Y'
PREFER|Column|notstart_task_hrs_flag|string(1)|Identifies whether hours can be logged on not-started activities|Y'
PREFER|Column|prestart_task_hrs_flag|string(1)|Identifies whether hours can be logged on activities before the start date|Y'
PREFER|Column|postend_task_hrs_flag|string(1)|Identifies whether hours can be logged on activities after the finish date|Y'
PREFER|Column|ermm_enabled_flag|string(1)|Indicates whether ERMM is available for the Project Architect|Y'
PREFER|Column|name_sep_char|string(2)|Character for separating concatenated code fields for WBS and Resource|
PREFER|Column|year_char|string(4)|Display character for years in time/duration fields|
PREFER|Column|month_char|string(4)|Display character for months in time/duration fields|
PREFER|Column|week_char|string(4)|Display character for weeks in time/duration fields|
PREFER|Column|day_char|string(4)|Display character for days in time/duration fields|
PREFER|Column|hour_char|string(4)|Display character for hours in time/duration fields|
PREFER|Column|minute_char|string(4)|Display character for minutes in time/duration fields|
PREFER|Column|ts_approval_type|string(20)|Identifies the order that PM's and RM's must approve level 2 approval timesheets|AT_PM_RM'
PREFER|Column|db_name|string(20)|Name for this database instance|
PREFER|Column|tasksum_period_type|string(20)|Spread summarization time period for TASKSUM table; Month/Week/Day|
PREFER|Column|trsrcsum_period_type|string(20)|Spread summarization time period for TRSRCSUM table; Month/Week/Day|
PREFER|Column|database_version|string(30)|Version identifier string for database schema|
PREFER|Column|min_pro_version|string(10)|Minimum Version identifier string for application|
PREFER|Column|phase_label|string(40)|Label for global WBS code|
PREFER|Column|ts_approve_user_id|integer|FK to USER table - identifies the user who is resource manager for time approval|
PREFER|Column|curr_id|integer|FK to CURRTYPE table - identifies the user's view currency|1
PREFER|Column|ev_user_pct|integer|User-defined percent complete for computing earned value|
PREFER|Column|ev_etc_user_value|double(22,2)|User-defined performance factor to compute earned-value estimate-to-complete|
PREFER|Column|ev_compute_type|string(20)|Technique for computing earned-value percent complete|
PREFER|Column|ev_etc_compute_type|string(20)|Technique for computing earned-value estimate-to-complete|
PREFER|Column|rpt_header_1|string(255)|Report header string for report authoring - choice 1|
PREFER|Column|rpt_header_2|string(255)|Report header string for report authoring - choice 2|
PREFER|Column|rpt_header_3|string(255)|Report header string for report authoring - choice 3|
PREFER|Column|rpt_footer_1|string(255)|Report footer string for report authoring - choice 1|
PREFER|Column|rpt_footer_2|string(255)|Report footer string for report authoring - choice 2|
PREFER|Column|rpt_footer_3|string(255)|Report footer string for report authoring - choice 3|
PREFER|Column|rpt_user_1|string(255)|Provides additional user information for report authoring - beyond header and footer|
PREFER|Column|rpt_user_2|string(255)|Provides additional user information for report authoring - beyond header and footer|
PREFER|Column|rpt_user_3|string(255)|Provides additional user information for report authoring - beyond header and footer|
PREFER|Column|license_data|blob|License string, encrypted|
PREFER|Column|max_role_level_cnt|integer|Maximum number of levels allowed in the role tree|
PREFER|Column|past_ts_cnt|integer|The number of past timesheets PR/TPR users are allowed to access|4
PREFER|Column|projinit_admin_user_id|integer|FK to USER table - identifies the user that is administrator of project initialization|
PREFER|Column|default_rsrc_sec_id|integer|FK to RSRC - Default rsrc id for rsrc security|
PREFER|Column|allow_user_time_period_flag|string(1)|Whether to allow app to display time value based on user time period pref instead of admin time period pref.|N'
PREFER|Column|exp_root_url|string(255)|Project control for Expedition - protocol, servername, port.|
PREFER|Column|ts_rsrc_def_asgn_actv_flag|string(1)|Resources can assign themselves to Activities by Default|Y'
PREFER|Column|ts_rsrc_def_asgn_out_actv_flag|string(1)|Resources can assign themselves to Activities by Default outside their OBS Access in this project.|Y'
PREFER|Column|datasource_id|integer|ETL to store the datasource_id which identifies the unique datasource in ETL|
PREFER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PREFER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PREFER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PREFER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PREFER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PREFER|Column|delete_date|date|Deleted date. Client maintained.|
PRMQUEUE|Column|queue_name|string(30)|queue name|
PRMQUEUE|Column|msg_key|string(32)|msg_key|
PRMQUEUE|Column|enqueue_date|date|enqueue date|
PRMQUEUE|Column|enqueue_user|string(255)|enqueue user|
PRMQUEUE|Column|status_code|string(10)|status code|
PRMQUEUE|Column|priority|integer|priority|
PRMQUEUE|Column|sender_name|string(255)|sender name|
PRMQUEUE|Column|dequeue_date|date|denqueu date|
PRMQUEUE|Column|dequeue_user|string(255)|dequeue user|
PRMQUEUE|Column|retry_count|integer|priority|
PRMQUEUE|Column|msg_type|string(255)|msg_type|
PRMQUEUE|Column|msg_sub_type|string(255)|msg sub type|
PRMQUEUE|Column|key1|string(255)|key1|
PRMQUEUE|Column|key2|string(255)|key2|
PRMQUEUE|Column|err_msg|string(4000)|error message|
PRMQUEUE|Column|queue_payload|string(4000)|queue payload|
PRMQUEUE|Column|queue_payload_extended|blob|queue_payload|
PROCGROUP|Column|proc_group_id|integer|Primary Key|
PROCGROUP|Column|seq_num|integer|Sequence number for sorting|
PROCGROUP|Column|proc_group_name|string(120)|Step Group Name|
PROCGROUP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROCGROUP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROCGROUP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROCGROUP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROCGROUP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROCGROUP|Column|delete_date|date|Deleted date. Client maintained.|
PROCITEM|Column|proc_item_id|integer|Primary Key|
PROCITEM|Column|proc_group_id|integer|FK to PROCGROUP|
PROCITEM|Column|seq_num|integer|Sequence number for sorting|
PROCITEM|Column|proc_name|string(120)|Step Item Name|
PROCITEM|Column|proc_wt|double(22,2)|Step Weight|
PROCITEM|Column|proc_descr|blob|Step Description|
PROCITEM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROCITEM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROCITEM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROCITEM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROCITEM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROCITEM|Column|delete_date|date|Deleted date. Client maintained.|
PROFILE|Column|prof_id|integer|FK to PROFILE table - identifies global security profile for the user|
PROFILE|Column|default_flag|string(1)|ID's default curves which cannot be edited by users|N'
PROFILE|Column|superuser_flag|string(1)|Identifies the superuser profile - can do anything, no individual privileges linked|N'
PROFILE|Column|scope_type|string(12)|Scope of profile - global or project|
PROFILE|Column|prof_name|string(100)|Profile name|
PROFILE|Column|prof_descr|string(255)|Profile description|
PROFILE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROFILE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROFILE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROFILE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROFILE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROFILE|Column|delete_date|date|Deleted date. Client maintained.|
PROFPRIV|Column|prof_id|integer|FK to PROFILE table - identifies global security profile for the user|
PROFPRIV|Column|priv_num|integer|Privilege number|
PROFPRIV|Column|allow_flag|string(1)|Identifies which privileges are allowed for this profile|N'
PROFPRIV|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROFPRIV|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROFPRIV|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROFPRIV|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROFPRIV|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROFPRIV|Column|delete_date|date|Deleted date. Client maintained.|
PROFPRIVX|Column|prof_id|integer||
PROFPRIVX|Column|priv_num|integer||
PROFPRIVX|Column|privlegename|string(255)||
PROFPRIVX|Column|create_date|date||sysdate
PROFPRIVX|Column|update_date|date||sysdate
PROJCOST|Column|cost_item_id|integer|Unique ID|
PROJCOST|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJCOST|Column|task_id|integer|FK to TASK table - identifies the task|
PROJCOST|Column|auto_compute_act_flag|string(1)|Indicates whether to automatically compute actual units based on activity duration completed|N'
PROJCOST|Column|cost_load_type|string(12)|Type of cost accrual over the activity duration - Start/End/Uniform|
PROJCOST|Column|acct_id|integer|FK to ACCOUNT table - identifies cost account for activity|
PROJCOST|Column|cost_type_id|integer|FK to COSTTYPE table - identifies the expense category|
PROJCOST|Column|target_cost|double(22,6)|Planned cost|
PROJCOST|Column|act_cost|double(22,6)|Actual cost|
PROJCOST|Column|remain_cost|double(22,6)|Remaining cost|
PROJCOST|Column|qty_name|string(30)|Unit of Measure for expense|
PROJCOST|Column|target_qty|double(22,6)|Planned units (hours)|
PROJCOST|Column|cost_per_qty|double(22,8)|Price per time|
PROJCOST|Column|po_number|string(32)|Document number (PO number, Contract number, etc)|
PROJCOST|Column|vendor_name|string(100)|Vendor name|
PROJCOST|Column|cost_name|string(120)|Expense name|
PROJCOST|Column|cost_descr|blob|Expense description|
PROJCOST|Column|pobs_id|integer|FK to POBS table|
PROJCOST|Column|cbs_id|integer|Unique ID|
PROJCOST|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJCOST|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJCOST|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJCOST|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJCOST|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJCOST|Column|delete_date|date|Deleted date. Client maintained.|
PROJCOSTX|Column|cost_item_id|integer||
PROJCOSTX|Column|activityid|string(255)||
PROJCOSTX|Column|activityname|string(255)||
PROJCOSTX|Column|actualunits|number||
PROJCOSTX|Column|atcompletioncost|number||
PROJCOSTX|Column|atcompletionunits|number||
PROJCOSTX|Column|costaccountid|string(255)||
PROJCOSTX|Column|costaccountname|string(255)||
PROJCOSTX|Column|expensecategoryname|string(255)||
PROJCOSTX|Column|expensepercentcomplete|number||
PROJCOSTX|Column|overbudget|string(1)||
PROJCOSTX|Column|projectid|string(255)||
PROJCOSTX|Column|remainingunits|number||
PROJCOSTX|Column|wbsobjectid|integer||
PROJCOSTX|Column|create_date|date||sysdate
PROJCOSTX|Column|update_date|date||sysdate
PROJDEPLMENT|Column|proj_deplmnt_id|integer|Unique ID|
PROJDEPLMENT|Column|proj_id|integer|References the project id of Project table|
PROJDEPLMENT|Column|deplmnt_id|integer|References the deployment id of GatewayDeployment table|
PROJDEPLMENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJDEPLMENT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJDEPLMENT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJDEPLMENT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJDEPLMENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJDEPLMENT|Column|delete_date|date|Deleted date. Client maintained.|
PROJECT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJECT|Column|fy_start_month_num|integer|Starting month number (1-12) for project fiscal year|
PROJECT|Column|chng_eff_cmp_pct_flag|string(1)|Indicates whether Project Satellite users edit activity percent complete (vs editing activity remaining units)|N'
PROJECT|Column|rsrc_self_add_flag|string(1)|Indicates whether resources can assign themselves to activities|Y'
PROJECT|Column|rsrc_role_match_flag|string(1)|staffing empty role assignments from team member application|N'
PROJECT|Column|rsrc_self_add_out_flag|string(1)|Indicates whether resources can assign themselves to activities outside Resource Manager access.|Y'
PROJECT|Column|allow_complete_flag|string(1)|Indicates whether primary resource can mark activities as 'Completed'|N'
PROJECT|Column|rsrc_multi_assign_flag|string(1)|Indicates whether same the resource can be assigned to an activity more than once|Y'
PROJECT|Column|checkout_flag|string(1)|Indicates whether the project is currently checked out|N'
PROJECT|Column|project_flag|string(1)|Indicates whether this is a project or an EPS node Y/N|Y'
PROJECT|Column|step_complete_flag|string(1)|Indicates whether activity physical percent complete is automatically computed from the activity steps completed|N'
PROJECT|Column|cost_qty_recalc_flag|string(1)|Indicates whether to recalculate quantity when cost is edited, for activity-resource assignments for which costs and quantity are linked together|N'
PROJECT|Column|sum_only_flag|string(1)|Indicates whether this project is contains summary data only or all data (activities, etc)|N'
PROJECT|Column|batch_sum_flag|string(1)|Indicates whether batch summarizer should include this project|Y'
PROJECT|Column|name_sep_char|string(2)|Character for separating concatenated code fields for WBS and Resource|
PROJECT|Column|def_complete_pct_type|string(10)|Default Complete percent Type for new activities - Units/Duration/Physical|CP_Drtn'
PROJECT|Column|proj_short_name|string(40)|Project code|
PROJECT|Column|acct_id|integer|FK to ACCOUNT table - identifies cost account for activity|
PROJECT|Column|orig_proj_id|integer|FK to PROJECT table - identifies the original project if this is a baseline project - else null|
PROJECT|Column|source_proj_id|integer|Original project id of What-if project|
PROJECT|Column|base_type_id|integer|FK to BASETYPE table - identifies the baseline type if this is a baseline project - else null|
PROJECT|Column|clndr_id|integer|FK to CALENDAR table - identifies the activity calendar|
PROJECT|Column|sum_base_proj_id|integer|Identifies the project's baseline to use for computing summaries|
PROJECT|Column|task_code_base|integer|Suffix base value for auto-increment of task code|
PROJECT|Column|task_code_step|integer|Suffix step value for auto-increment of task code|
PROJECT|Column|priority_num|integer|Project priority, used in multi-project resource leveling|
PROJECT|Column|wbs_max_sum_level|integer|The maximum level within the project's WBS to perform summarization WBS max summarization level|
PROJECT|Column|risk_level|integer|Project risk level: 5 - Very Low, 4 - Low, 3 - Medium, 2 - High, 1 - Very High Risk Level|
PROJECT|Column|strgy_priority_num|integer|Strategic priority, range 1 to 10,000|
PROJECT|Column|last_checksum|integer|A checksum-like field indicating that resource data has been modified and needs to be re-summarized|
PROJECT|Column|critical_drtn_hr_cnt|double(22,2)|Duration of float for marking project activities as critical path|
PROJECT|Column|def_cost_per_qty|double(22,8)|Default price / time for activities without resources|
PROJECT|Column|last_recalc_date|date|Current data date for project|
PROJECT|Column|plan_start_date|date|Project planned start date|
PROJECT|Column|plan_end_date|date|Project must-finish-by date|
PROJECT|Column|scd_end_date|date|Project scheduled finish date (computed by scheduler)|
PROJECT|Column|add_date|date|Date risk was identified|sysdate
PROJECT|Column|sum_data_date|date|As-of date for the current summary data|
PROJECT|Column|last_tasksum_date|date|Date when the project tasksum data was last summarized by the Summarizer.|
PROJECT|Column|fcst_start_date|date|Forecast start date (from manual resource leveling)|
PROJECT|Column|def_duration_type|string(12)|Default duration type for new activities|
PROJECT|Column|task_code_prefix|string(20)|Prefix for auto-increment of task code|
PROJECT|Column|guid|string(22)|Global unique ID|
PROJECT|Column|def_qty_type|string(24)|Time units for default cost / time|
PROJECT|Column|add_by_name|string(255)|User adding the issue|
PROJECT|Column|web_local_root_path|string(120)|Root directory for project website files|
PROJECT|Column|proj_url|string(200)|Project website URL|
PROJECT|Column|def_rate_type|string(14)|Default rate type when adding resource assignments to a project|
PROJECT|Column|act_this_per_link_flag|string(1)|Indicates if actual units and cost are linked to actual-this-period units and cost|Y'
PROJECT|Column|def_task_type|string(12)|Default task types|TT_Task'
PROJECT|Column|act_pct_link_flag|string(1)|Indicates if actual units and cost should be recalculated when percent complete changes|N'
PROJECT|Column|add_act_remain_flag|string(1)|Indicates if to add Actual to Remaining or subtract Actual from At Complete when Actual Units and Cost are updated|Y'
PROJECT|Column|critical_path_type|string(12)|Indicates critical path activities are identified for the project, using either total float or longest path|CT_TotFloat'
PROJECT|Column|task_code_prefix_flag|string(1)|Indicates how to auto-number Activity ID for new activities - Y/N - Y means use the selected activity's Activity ID as prefix, N means use standard auto-numbering based on the Prefix, Suffix|N'
PROJECT|Column|def_rollup_dates_flag|string(1)|Indicates if the rsource assignments flag should be set to True or False when an assignment is added.|Y'
PROJECT|Column|rem_target_link_flag|string(1)|Indicates whether budget/planned units and costs should be recalculated when remaining and/or at completion units and costs change.|Y'
PROJECT|Column|reset_planned_flag|string(1)|Indicates whether to reset remaining duration / units to planned, or reset planned duration / units to remaining. Y = reset planned duration / units to remaining. N= reset remaining duration / units to planned|Y'
PROJECT|Column|allow_neg_act_flag|string(1)|Indicates if negative actual units are allowing on assignments during apply actual from timesheet.|N'
PROJECT|Column|rsrc_id|integer|Resource Id of the resource responsible for the project.|
PROJECT|Column|msp_managed_flag|string(1)|Indicates project is managed by Microsoft project.|N'
PROJECT|Column|msp_update_actuals_flag|string(1)|Indicates project actuals need to be updated.|N'
PROJECT|Column|checkout_date|date|ndicates the time and date that a project was checked out. Once the project is checked in, this field will be empty.|
PROJECT|Column|checkout_user_id|integer|Indicates the user that checked out the project. Once the project is checked in, this field will be empty.|
PROJECT|Column|sum_assign_level|string(12)|Summarizer assginment level|SL_Taskrsrc'
PROJECT|Column|last_fin_dates_id|integer|Storing last financial period id|
PROJECT|Column|use_project_baseline_flag|string(1)|Indicates that the project baseline should be used for earned value calculations|Y'
PROJECT|Column|last_baseline_update_date|date|Last time a baseline was updated|
PROJECT|Column|ts_rsrc_vw_compl_asgn_flag|string(1)|Timesheet resources can view completed Resource Assignments|N'
PROJECT|Column|ts_rsrc_mark_act_finish_flag|string(1)|Timesheet resources can edit resource assignment Actual dates|N'
PROJECT|Column|ts_rsrc_vw_inact_actv_flag|string(1)|Timesheet resources can view Inactive Project Activities|N'
PROJECT|Column|cr_external_key|string(4000)|Content repository unique key|
PROJECT|Column|apply_actuals_date|date|date when actuals applied to project|
PROJECT|Column|description|string(500)|Project description|
PROJECT|Column|intg_proj_type|string(7)|For Identifying project type as erp or fusion|
PROJECT|Column|matrix_id|integer|risk matrix id|
PROJECT|Column|location_id|integer|Project Location|
PROJECT|Column|px_last_update_date|date|Last time project was updated by the Plus Service|
PROJECT|Column|px_priority|double(,0)|Priority for Plus calculation between 0 and 99|50
PROJECT|Column|px_next_date|date|Date for next force processing of this project in Plus service|
PROJECT|Column|px_enable_publication_flag|string(1)|indicates whether project is enabled for publication|Y'
PROJECT|Column|last_level_date|date|last level date for project|
PROJECT|Column|last_schedule_date|date|last schedule date for project|
PROJECT|Column|px_safety_date|date|Px Safety date for project|
PROJECT|Column|control_updates_flag|string(1)|Indicates whether the project status updates must be approved before commiting changes|N'
PROJECT|Column|hist_interval|string(25)|Analytics use for historic trending of interval|Month'
PROJECT|Column|hist_level|string(10)|Analytics use for historic trending level|HL_None'
PROJECT|Column|schedule_type|string(40)|Schedule type to use|
PROJECT|Column|pre_pess_start_date|date|Pre-Response Project Pessimistic Start Date - read only - for Risk Integration with Primavera Cloud|
PROJECT|Column|pre_pess_finish_date|date|Pre-Response Project Pessimistic Finish Date - read only- for Risk Integration with Primavera Cloud|
PROJECT|Column|post_pess_start_date|date|Post-Response Project Pessimistic Start Date - read only- for Risk Integration with Primavera Cloud|
PROJECT|Column|post_pess_finish_date|date|Post-Response Project Pessimistic Finish Date - read only- for Risk Integration with Primavera Cloud|
PROJECT|Column|allow_update_date_flag|string(1)|Allow primary resources to update activity level dates|Y'
PROJECT|Column|fintmpl_id|integer|FK to FINTMPL table - identifies financial template|
PROJECT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJECT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJECT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJECT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJECT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJECT|Column|delete_date|date|Deleted date. Client maintained.|
PROJECT|Column|proj_update_date|date|Project last date updated. Trigger maintained.|
PROJECT|Column|publish_spread_assign_level|string(12)|Project spread assignment level track|SL_Taskrsrc'
PROJECT|Column|etl_interval|integer|Etl interval tracking for report|24
PROJECT|Column|etl_hour|integer|Etl hour tracking for report|0
PROJECT|Column|enable_prime_sync_flag|string(1)|Indicates whether the project enabled for p6prime sync process|
PROJECTCODEHIERARCHY|Column|codetypeobjectid|integer||
PROJECTCODEHIERARCHY|Column|codetypename|string(60)||
PROJECTCODEHIERARCHY|Column|codetypesequencenumber|integer||
PROJECTCODEHIERARCHY|Column|codetypeissecure|string(1)||
PROJECTCODEHIERARCHY|Column|parentcodevalueobjectid|integer||
PROJECTCODEHIERARCHY|Column|parentcodevaluename|string(100)||
PROJECTCODEHIERARCHY|Column|parentcodevalueshortname|string(60)||
PROJECTCODEHIERARCHY|Column|parentcodevaluesequencenumber|integer||
PROJECTCODEHIERARCHY|Column|childcodevalueobjectid|integer||
PROJECTCODEHIERARCHY|Column|childcodevaluename|string(100)||
PROJECTCODEHIERARCHY|Column|childcodevalueshortname|string(60)||
PROJECTCODEHIERARCHY|Column|childcodevaluesequencenumber|integer||
PROJECTCODEHIERARCHY|Column|parentlevelsbelowroot|integer||
PROJECTCODEHIERARCHY|Column|childlevelsbelowroot|integer||
PROJECTCODEHIERARCHY|Column|levelsbetween|integer||
PROJECTCODEHIERARCHY|Column|childhaschildren|string(1)||
PROJECTCODEHIERARCHY|Column|fullpathname|string(4000)||
PROJECTCODEHIERARCHY|Column|codetypeweight|double(13,6)||
PROJECTCODEHIERARCHY|Column|maxcodevalueweight|double(13,6)||
PROJECTCODEHIERARCHY|Column|parentcodevalueweight|double(13,6)||
PROJECTCODEHIERARCHY|Column|childcodevalueweight|double(13,6)||
PROJECTCOSTCBSSPREAD|Column|cost_type_id|integer|FK to COSTTYPE table - identifies the expense category|
PROJECTCOSTCBSSPREAD|Column|cbs_id|integer|FK to CBS table - identifies the cbs|
PROJECTCOSTCBSSPREAD|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJECTCOSTCBSSPREAD|Column|spread_date|date|Start Date|
PROJECTCOSTCBSSPREAD|Column|target_qty|double(22,6)|Planned units|
PROJECTCOSTCBSSPREAD|Column|act_qty|double(22,6)|Actual units|
PROJECTCOSTCBSSPREAD|Column|act_this_per_qty|double(22,6)|Actual period units|
PROJECTCOSTCBSSPREAD|Column|remain_qty|double(22,6)|Remaning units|
PROJECTCOSTCBSSPREAD|Column|total_qty|double(22,6)|At Completion units|
PROJECTCOSTCBSSPREAD|Column|total_period_qty|double(22,6)|At completion period units|
PROJECTCOSTCBSSPREAD|Column|target_cost|double(22,6)|Planned Cost|
PROJECTCOSTCBSSPREAD|Column|act_cost|double(22,6)|Actual cost|
PROJECTCOSTCBSSPREAD|Column|act_this_period_cost|double(22,6)|Actual Period cost|
PROJECTCOSTCBSSPREAD|Column|remain_cost|double(22,6)|Remaining cost|
PROJECTCOSTCBSSPREAD|Column|total_cost|double(22,6)|At completion cost|
PROJECTCOSTCBSSPREAD|Column|total_period_cost|double(22,6)|At completion period cost|
PROJECTSPREAD|Column|objectid|integer||
PROJECTSPREAD|Column|id|string(40)||
PROJECTSPREAD|Column|name|string(100)||
PROJECTSPREAD|Column|parentepsobjectid|integer||
PROJECTSPREAD|Column|obsobjectid|integer||
PROJECTSPREAD|Column|obsname|string(100)||
PROJECTSPREAD|Column|startdate|date||
PROJECTSPREAD|Column|enddate|date||
PROJECTSPREAD|Column|actuallaborunits|double(13,6)||
PROJECTSPREAD|Column|actualnonlaborunits|double(13,6)||
PROJECTSPREAD|Column|atcompletionlaborunits|double(13,6)||
PROJECTSPREAD|Column|atcompletionnonlaborunits|double(13,6)||
PROJECTSPREAD|Column|baselineplannedlaborunits|double(13,6)||
PROJECTSPREAD|Column|baselineplannednonlaborunits|double(13,6)||
PROJECTSPREAD|Column|earnedvaluelaborunits|double(13,6)||
PROJECTSPREAD|Column|estimateatcompletionlaborunits|double(13,6)||
PROJECTSPREAD|Column|estimatetocompletelaborunits|double(13,6)||
PROJECTSPREAD|Column|plannedlaborunits|double(13,6)||
PROJECTSPREAD|Column|plannednonlaborunits|double(13,6)||
PROJECTSPREAD|Column|plannedvaluelaborunits|double(13,6)||
PROJECTSPREAD|Column|remaininglaborunits|double(13,6)||
PROJECTSPREAD|Column|remainingnonlaborunits|double(13,6)||
PROJECTSPREAD|Column|actualcost|double(13,6)||
PROJECTSPREAD|Column|actualexpensecost|double(13,6)||
PROJECTSPREAD|Column|actuallaborcost|double(13,6)||
PROJECTSPREAD|Column|actualmaterialcost|double(13,6)||
PROJECTSPREAD|Column|actualnonlaborcost|double(13,6)||
PROJECTSPREAD|Column|actualtotalcost|double(13,6)||
PROJECTSPREAD|Column|atcompletionexpensecost|double(13,6)||
PROJECTSPREAD|Column|atcompletionlaborcost|double(13,6)||
PROJECTSPREAD|Column|atcompletionmaterialcost|double(13,6)||
PROJECTSPREAD|Column|atcompletionnonlaborcost|double(13,6)||
PROJECTSPREAD|Column|atcompletiontotalcost|double(13,6)||
PROJECTSPREAD|Column|baselineplannedexpensecost|double(13,6)||
PROJECTSPREAD|Column|baselineplannedlaborcost|double(13,6)||
PROJECTSPREAD|Column|baselineplannedmaterialcost|double(13,6)||
PROJECTSPREAD|Column|baselineplannednonlaborcost|double(13,6)||
PROJECTSPREAD|Column|baselineplannedtotalcost|double(13,6)||
PROJECTSPREAD|Column|earnedvaluecost|double(13,6)||
PROJECTSPREAD|Column|estimateatcompletioncost|double(13,6)||
PROJECTSPREAD|Column|estimatetocompletecost|double(13,6)||
PROJECTSPREAD|Column|plannedexpensecost|double(13,6)||
PROJECTSPREAD|Column|plannedlaborcost|double(13,6)||
PROJECTSPREAD|Column|plannedmaterialcost|double(13,6)||
PROJECTSPREAD|Column|plannednonlaborcost|double(13,6)||
PROJECTSPREAD|Column|plannedtotalcost|double(13,6)||
PROJECTSPREAD|Column|plannedvaluecost|double(13,6)||
PROJECTSPREAD|Column|remainingexpensecost|double(13,6)||
PROJECTSPREAD|Column|remaininglaborcost|double(13,6)||
PROJECTSPREAD|Column|remainingmaterialcost|double(13,6)||
PROJECTSPREAD|Column|remainingnonlaborcost|double(13,6)||
PROJECTSPREAD|Column|remainingtotalcost|double(13,6)||
PROJECTX|Column|proj_id|integer||
PROJECTX|Column|annualdiscountrate|number||
PROJECTX|Column|anticipatedfinishdate|date||
PROJECTX|Column|anticipatedstartdate|date||
PROJECTX|Column|containssummarydata|string(1)||
PROJECTX|Column|currentbudget|number||
PROJECTX|Column|currentvariance|number||
PROJECTX|Column|datadate|date||
PROJECTX|Column|discountapplicationperiod|string(24)||
PROJECTX|Column|distributedcurrentbudget|number||
PROJECTX|Column|earnedvaluecomputetype|string(255)||
PROJECTX|Column|earnedvalueetccomputetype|string(255)||
PROJECTX|Column|earnedvalueetcuservalue|number||
PROJECTX|Column|earnedvalueuserpercent|number||
PROJECTX|Column|finishdate|date||
PROJECTX|Column|forecastfinishdate|date||
PROJECTX|Column|forecaststartdate|date||
PROJECTX|Column|independentetclaborunits|number||
PROJECTX|Column|independentetctotalcost|number||
PROJECTX|Column|last_fin_dates_id|integer|Storing last financial period id|
PROJECTX|Column|name|string(255)||
PROJECTX|Column|obsname|string(255)||
PROJECTX|Column|obsobjectid|integer||
PROJECTX|Column|originalbudget|number||
PROJECTX|Column|overallprojectscore|number||
PROJECTX|Column|parentepsobjectid|integer||
PROJECTX|Column|proposedbudget|number||
PROJECTX|Column|risklevel|string(24)||
PROJECTX|Column|riskscore|integer||
PROJECTX|Column|riskexposure|number||
PROJECTX|Column|startdate|date||
PROJECTX|Column|status|string(24)||
PROJECTX|Column|sumaccountingvarbylaborunits|number||
PROJECTX|Column|sumaccountingvariancebycost|number||
PROJECTX|Column|sumactthisperiodmaterialcost|number||
PROJECTX|Column|sumactthisperiodnonlaborcost|number||
PROJECTX|Column|sumactthisperiodnonlaborunits|number||
PROJECTX|Column|sumactualthisperiodlaborcost|number||
PROJECTX|Column|sumactualthisperiodlaborunits|number||
PROJECTX|Column|sumatcompletionmaterialcost|number||
PROJECTX|Column|sumatcompletionnonlaborcost|number||
PROJECTX|Column|sumatcompletionnonlaborunits|number||
PROJECTX|Column|sumatcompletiontotalcostvar|number||
PROJECTX|Column|sumbaselinecompactivitycount|number||
PROJECTX|Column|sumbaselinenotstartedactcnt|number||
PROJECTX|Column|sumblinprogressactivitycount|number||
PROJECTX|Column|sumbudgetatcmpbylaborunits|number||
PROJECTX|Column|sumbudgetatcompletionbycost|number||
PROJECTX|Column|sumcostperfindexbycost|number||
PROJECTX|Column|sumcostperfindexbylaborunits|number||
PROJECTX|Column|sumcostvariancebylaborunits|number||
PROJECTX|Column|sumcostvarindexbylaborunits|number||
PROJECTX|Column|sumdurationpercentofplanned|number||
PROJECTX|Column|sumeacbycost|number||
PROJECTX|Column|sumeacbylaborunits|number||
PROJECTX|Column|sumeachighpctbylaborunits|number||
PROJECTX|Column|sumeaclowpctbylaborunits|number||
PROJECTX|Column|sumetcbycost|number||
PROJECTX|Column|sumetcbylaborunits|number||
PROJECTX|Column|sumexpensecostpctcomplete|number||
PROJECTX|Column|sumlaborcostpercentcomplete|number||
PROJECTX|Column|sumlaborunitspercentcomplete|number||
PROJECTX|Column|sumactivitycount|number||
PROJECTX|Column|sumactualduration|number||
PROJECTX|Column|sumactualexpensecost|number||
PROJECTX|Column|sumactualfinishdate|date||
PROJECTX|Column|summaxactualfinishdate|date||
PROJECTX|Column|summaxrestartdate|date||
PROJECTX|Column|sumactuallaborcost|number||
PROJECTX|Column|sumactuallaborunits|number||
PROJECTX|Column|sumactualmaterialcost|number||
PROJECTX|Column|sumactualnonlaborcost|number||
PROJECTX|Column|sumactualnonlaborunits|number||
PROJECTX|Column|sumactualstartdate|date||
PROJECTX|Column|sumactualthisperiodcost|number||
PROJECTX|Column|sumactualtotalcost|number||
PROJECTX|Column|sumactualvaluebycost|number||
PROJECTX|Column|sumactualvaluebylaborunits|number||
PROJECTX|Column|sumatcompletionduration|number||
PROJECTX|Column|sumatcompletionexpensecost|number||
PROJECTX|Column|sumatcompletionlaborcost|number||
PROJECTX|Column|sumatcompletionlaborunits|number||
PROJECTX|Column|sumatcompletiontotalcost|number||
PROJECTX|Column|sumbaselineduration|number||
PROJECTX|Column|sumbaselineexpensecost|number||
PROJECTX|Column|sumbaselinefinishdate|date||
PROJECTX|Column|sumbaselinelaborcost|number||
PROJECTX|Column|sumbaselinelaborunits|number||
PROJECTX|Column|sumbaselinematerialcost|number||
PROJECTX|Column|sumbaselinenonlaborcost|number||
PROJECTX|Column|sumbaselinenonlaborunits|number||
PROJECTX|Column|sumbaselinestartdate|date||
PROJECTX|Column|sumbaselinetotalcost|number||
PROJECTX|Column|sumcompletedactivitycount|number||
PROJECTX|Column|sumcostpercentcomplete|number||
PROJECTX|Column|sumcostpercentofplanned|number||
PROJECTX|Column|sumcostvariancebycost|number||
PROJECTX|Column|sumcostvarianceindex|number||
PROJECTX|Column|sumcostvarianceindexbycost|number||
PROJECTX|Column|sumdurationpercentcomplete|number||
PROJECTX|Column|sumdurationvariance|number||
PROJECTX|Column|sumearnedvaluebycost|number||
PROJECTX|Column|sumearnedvaluebylaborunits|number||
PROJECTX|Column|sumexpensecostvariance|number||
PROJECTX|Column|sumfinishdatevariance|number||
PROJECTX|Column|suminprogressactivitycount|number||
PROJECTX|Column|sumlaborcostvariance|number||
PROJECTX|Column|sumlaborunitsvariance|number||
PROJECTX|Column|summaterialcostvariance|number||
PROJECTX|Column|sumnonlaborcostvariance|number||
PROJECTX|Column|sumnonlaborunitsvariance|number||
PROJECTX|Column|sumnotstartedactivitycount|number||
PROJECTX|Column|sumplannedvaluebycost|number||
PROJECTX|Column|sumprogressfinishdate|date||
PROJECTX|Column|sumremainingduration|number||
PROJECTX|Column|sumremainingexpensecost|number||
PROJECTX|Column|sumremainingfinishdate|date||
PROJECTX|Column|sumremaininglaborcost|number||
PROJECTX|Column|sumremaininglaborunits|number||
PROJECTX|Column|sumremainingmaterialcost|number||
PROJECTX|Column|sumremainingnonlaborcost|number||
PROJECTX|Column|sumremainingnonlaborunits|number||
PROJECTX|Column|sumremainingstartdate|date||
PROJECTX|Column|sumremainingtotalcost|number||
PROJECTX|Column|sumschedulepercentcomplete|number||
PROJECTX|Column|sumperformancepercentcomplete|number||
PROJECTX|Column|sumschedulevariancebycost|number||
PROJECTX|Column|sumschedulevarianceindex|number||
PROJECTX|Column|sumstartdatevariance|number||
PROJECTX|Column|sumtotalcostvariance|number||
PROJECTX|Column|sumtotalfloat|number||
PROJECTX|Column|sumunitspercentcomplete|number||
PROJECTX|Column|summaterialcostpctcomplete|number||
PROJECTX|Column|sumnonlaborcostpctcomplete|number||
PROJECTX|Column|sumnonlaborunitspctcomplete|number||
PROJECTX|Column|sumperfpctcmpbylaborunits|number||
PROJECTX|Column|sumplannedvaluebylaborunits|number||
PROJECTX|Column|sumschdpctcmpbylaborunits|number||
PROJECTX|Column|sumschdperfindexbylaborunits|number||
PROJECTX|Column|sumschdvariancebylaborunits|number||
PROJECTX|Column|sumschdvarianceindexbycost|number||
PROJECTX|Column|sumschdvarindexbylaborunits|number||
PROJECTX|Column|sumscheduleperfindexbycost|number||
PROJECTX|Column|sumtocompleteperfindexbycost|number||
PROJECTX|Column|sumvaratcmpbylaborunits|number||
PROJECTX|Column|sumearlystartdate|date||
PROJECTX|Column|sumearlyenddate|date||
PROJECTX|Column|sumlatestartdate|date||
PROJECTX|Column|sumlateenddate|date||
PROJECTX|Column|summaxcalendarid|number||
PROJECTX|Column|summincalendarid|number||
PROJECTX|Column|totalbenefitplan|number||
PROJECTX|Column|totalbenefitplantally|number||
PROJECTX|Column|totalfunding|number||
PROJECTX|Column|totalspendingplan|number||
PROJECTX|Column|totalspendingplantally|number||
PROJECTX|Column|unallocatedbudget|number||
PROJECTX|Column|undistributedcurrentvariance|number||
PROJECTX|Column|sumactualprogressdate|date||
PROJECTX|Column|netpresentvalue|double(13,6)||
PROJECTX|Column|returnoninvestment|double(13,6)||
PROJECTX|Column|paybackperiod|integer||
PROJECTX|Column|sumplannedstartdate|date||
PROJECTX|Column|sumplannedfinishdate|date||
PROJECTX|Column|sumplannedduration|number||
PROJECTX|Column|sumplannedlaborunits|number||
PROJECTX|Column|sumplannednonlaborunits|number||
PROJECTX|Column|sumplannedlaborcost|number||
PROJECTX|Column|sumplannednonlaborcost|number||
PROJECTX|Column|sumplannedexpensecost|number||
PROJECTX|Column|sumplannedmaterialcost|number||
PROJECTX|Column|sumplannedtotalcost|number||
PROJECTX|Column|locationname|string(255)|Name for this location|
PROJECTX|Column|fintmpl_id|integer|FK to FINTMPL table - identifies financial template|
PROJECTX|Column|create_date|date||sysdate
PROJECTX|Column|update_date|date||sysdate
PROJECTX|Column|update_dim_hash|number||0
PROJECTX|Column|update_dim_date|date||sysdate
PROJEST|Column|proj_est_id|integer|Unique ID|
PROJEST|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJEST|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PROJEST|Column|applied_flag|string(1)|Indicates whether the estimate was actually applied to activities|N'
PROJEST|Column|rsrc_type|string(10)|Resource type Labor, Equipment, or Material|RT_Labor'
PROJEST|Column|est_type|string(20)|Estimate type: top-down function point, top-down user-defined or bottom-up|
PROJEST|Column|est_name|string(120)|Estimate name|
PROJEST|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
PROJEST|Column|bu_cmplx_value|integer|Size and complexity value if bottom-up estimate|
PROJEST|Column|adj_mult_pct|integer|Adjustment factor for estimated units|
PROJEST|Column|fp_cnt|integer|Adjusted function-point count, if function-point estimate|
PROJEST|Column|fp_cmplx_value|integer|Project complexity value, if function-point estimate|
PROJEST|Column|fp_unadj_cnt|integer|Unadjusted function-point count, if function-point estimate|
PROJEST|Column|est_task_cnt|integer|Number of activities included in estimate|
PROJEST|Column|fp_prod_avg_value|double(22,2)|Average productivity value if function-point estimate|
PROJEST|Column|est_qty|double(22,6)|Estimated units - unadjusted|
PROJEST|Column|est_date|date|Date of estimate|
PROJEST|Column|est_notes|blob|Estimate notes|
PROJEST|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJEST|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJEST|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJEST|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJEST|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJEST|Column|delete_date|date|Deleted date. Client maintained.|
PROJFUND|Column|proj_fund_id|integer|Unique internal ID|
PROJFUND|Column|fund_id|integer|FK to FUNDSRC table - identifies the funding source|
PROJFUND|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJFUND|Column|fund_cost|double(22,6)|Amount of funding Amount|
PROJFUND|Column|fund_wt|double(22,2)|Relative contribution of funding share|
PROJFUND|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJFUND|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJFUND|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJFUND|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJFUND|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJFUND|Column|delete_date|date|Deleted date. Client maintained.|
PROJFUNDX|Column|proj_fund_id|integer||
PROJFUNDX|Column|epsid|string(255)||
PROJFUNDX|Column|epsname|string(255)||
PROJFUNDX|Column|epsobjectid|integer||
PROJFUNDX|Column|projectid|string(255)||
PROJFUNDX|Column|create_date|date||sysdate
PROJFUNDX|Column|update_date|date||sysdate
PROJISSU|Column|issue_id|integer|Unique ID|
PROJISSU|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJISSU|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
PROJISSU|Column|priority_type|string(12)|Activity priority level|
PROJISSU|Column|status_code|string(12)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
PROJISSU|Column|issue_name|string(100)|Issue name|
PROJISSU|Column|thresh_id|integer|Unique ID|
PROJISSU|Column|track_view_id|integer|Unique ID|
PROJISSU|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PROJISSU|Column|task_id|integer|FK to TASK table - identifies the task|
PROJISSU|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
PROJISSU|Column|thresh_parm_id|integer|Unique ID|
PROJISSU|Column|base_proj_id|integer|FK to PROJECT table - identifies the baseline project the issue measured against|
PROJISSU|Column|workspace_id|integer|FK to WORKSPACE|
PROJISSU|Column|issue_value|double(22,2)|Actual value of the threshold parameter causing the issue|
PROJISSU|Column|lo_parm_value|double(22,2)|Lower threshold value - if actual threshold parameter value below this, create an issue|
PROJISSU|Column|hi_parm_value|double(22,2)|Upper threshold value - if actual threshold parameter value above this, create an issue|
PROJISSU|Column|add_by_name|string(255)|User adding the issue|
PROJISSU|Column|resolv_date|date|Resolution Date|
PROJISSU|Column|add_date|date|Date risk was identified|
PROJISSU|Column|issue_notes|blob|Issue notes|
PROJISSU|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJISSU|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJISSU|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJISSU|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJISSU|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJISSU|Column|delete_date|date|Deleted date. Client maintained.|
PROJISSUX|Column|issue_id|integer||
PROJISSUX|Column|activityid|string(255)||
PROJISSUX|Column|activityname|string(255)||
PROJISSUX|Column|obsname|string(255)||
PROJISSUX|Column|projectid|string(255)||
PROJISSUX|Column|rawtextnote|clob||
PROJISSUX|Column|resourceid|string(255)||
PROJISSUX|Column|resourcename|string(255)||
PROJISSUX|Column|wbscode|string(255)||
PROJISSUX|Column|wbsname|string(255)||
PROJISSUX|Column|create_date|date||sysdate
PROJISSUX|Column|update_date|date||sysdate
PROJPCAT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJPCAT|Column|proj_catg_type_id|integer|FK to PCATTYPE table - identifies the project code type|
PROJPCAT|Column|proj_catg_id|integer|FK to PCATVAL table - identifies the project code value|
PROJPCAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJPCAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJPCAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJPCAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJPCAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJPCAT|Column|delete_date|date|Deleted date. Client maintained.|
PROJPCATX|Column|proj_id|integer||
PROJPCATX|Column|proj_catg_type_id|integer||
PROJPCATX|Column|projectcodedescription|string(255)||
PROJPCATX|Column|projectcodetypename|string(255)||
PROJPCATX|Column|projectcodevalue|string(255)||
PROJPCATX|Column|projectname|string(255)||
PROJPCATX|Column|issecurecode|string(1)||
PROJPCATX|Column|create_date|date||sysdate
PROJPCATX|Column|update_date|date||sysdate
PROJPROP|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJPROP|Column|prop_name|string(32)|Property name|
PROJPROP|Column|prop_value|blob|Property value|
PROJPROP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJPROP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJPROP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJPROP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJPROP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJPROP|Column|delete_date|date|Deleted date. Client maintained.|
PROJRISK|Column|risk_id|integer|FK to PROJRISK table - identifies the risk|
PROJRISK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJRISK|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PROJRISK|Column|add_date|date|Date risk was identified|
PROJRISK|Column|priority_type|string(12)|Activity priority level|
PROJRISK|Column|status_code|string(12)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
PROJRISK|Column|risk_name|string(120)|Risk name|
PROJRISK|Column|risk_type_id|integer|Unique ID|
PROJRISK|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
PROJRISK|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
PROJRISK|Column|prbly_pct|integer|Risk probability of occurence|
PROJRISK|Column|impact_work_qty|double(22,6)|Impact labor units if risk occurs|
PROJRISK|Column|impact_equip_qty|double(22,6)|Impact non-labor units if risk occurs|
PROJRISK|Column|impact_expense_cost|double(22,6)|Impact expense cost if risk occurs|
PROJRISK|Column|impact_date|date|Date when risk first impacts|
PROJRISK|Column|impact_mat_qty|double(22,6)|Impact material cost|
PROJRISK|Column|risk_descr|blob|Risk description|
PROJRISK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJRISK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJRISK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJRISK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJRISK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJRISK|Column|delete_date|date|Deleted date. Client maintained.|
PROJSET|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJSET|Column|setting_name|string(255)|Name of Setting|
PROJSET|Column|setting_value|string(4000)|Actual Value of setting|
PROJSET|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJSET|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJSET|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJSET|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJSET|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJSET|Column|delete_date|date|Deleted date. Client maintained.|
PROJTHRS|Column|thresh_id|integer|Unique ID|
PROJTHRS|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJTHRS|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
PROJTHRS|Column|thresh_parm_id|integer|Unique ID|
PROJTHRS|Column|status_code|string(12)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
PROJTHRS|Column|priority_type|string(12)|Activity priority level|PT_Normal'
PROJTHRS|Column|thresh_type|string(12)|Threshold type - threshold detail level to monitor - activity/WBS|TM_WBS'
PROJTHRS|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PROJTHRS|Column|track_view_id|integer|Unique ID|
PROJTHRS|Column|lo_parm_value|double(22,2)|Lower threshold value - if actual threshold parameter value below this, create an issue|
PROJTHRS|Column|hi_parm_value|double(22,2)|Upper threshold value - if actual threshold parameter value above this, create an issue|
PROJTHRS|Column|window_start|string(50)|Start of time window to monitor (ie, DD - 10d)|
PROJTHRS|Column|window_end|string(50)|End of time window to monitor (ie, DD + 45d)|
PROJTHRS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJTHRS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJTHRS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJTHRS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJTHRS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJTHRS|Column|delete_date|date|Deleted date. Client maintained.|
PROJWBS|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PROJWBS|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJWBS|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
PROJWBS|Column|seq_num|integer|Sequence number for sorting|
PROJWBS|Column|est_wt|double(22,2)|Estimation weight, for top-down estimation|
PROJWBS|Column|proj_node_flag|string(1)|Indicates whether this WBS node corresponds to a project|Y'
PROJWBS|Column|sum_data_flag|string(1)|Indicates whether summarized data is available for this WBS, in the TASKSUM table|N'
PROJWBS|Column|status_code|string(20)|Indicates whether status of a project is Active, Inactive, Planned or What-If|
PROJWBS|Column|wbs_short_name|string(40)|WBS code|
PROJWBS|Column|wbs_name|string(100)|WBS name|
PROJWBS|Column|phase_id|integer|FK to PHASE table - identifies the WBS code value|
PROJWBS|Column|parent_wbs_id|integer|FK to PROJWBS table - identifies parent in WBS hierarchy|
PROJWBS|Column|ev_user_pct|integer|User-defined percent complete for computing earned value|
PROJWBS|Column|ev_etc_user_value|double(22,2)|User-defined performance factor to compute earned-value estimate-to-complete|
PROJWBS|Column|orig_cost|double(22,6)|Original Budget|
PROJWBS|Column|indep_remain_total_cost|double(22,6)|Independent ETC total cost|
PROJWBS|Column|ann_dscnt_rate_pct|double(22,6)|Annual discount rate stored as percent|
PROJWBS|Column|dscnt_period_type|string(20)|Discount application period, Month/Quarter/Year|
PROJWBS|Column|indep_remain_work_qty|double(22,6)|Independent ETC labor units|
PROJWBS|Column|anticip_start_date|date|Anticipated start|
PROJWBS|Column|anticip_end_date|date|Anticipated finish|
PROJWBS|Column|ev_compute_type|string(20)|Technique for computing earned-value percent complete|
PROJWBS|Column|ev_etc_compute_type|string(20)|Technique for computing earned-value estimate-to-complete|
PROJWBS|Column|resp_team_id|integer|FK to RFOLIO|
PROJWBS|Column|iteration_id|integer|FK to ITERATION|
PROJWBS|Column|guid|string(22)|Global unique ID|
PROJWBS|Column|tmpl_guid|string(22)|Methodology global unique ID|
PROJWBS|Column|original_qty|double(22,6)|Original Quantity|
PROJWBS|Column|rqmt_rem_qty|double(22,6)|Remaining quantity on requirement|
PROJWBS|Column|intg_type|string(100)|For Identifying project type as erp or fusion|
PROJWBS|Column|intg_wbs|string(1)|Gateway Integration|N'
PROJWBS|Column|workpackage_flag|string(1)|indicates if WBS is a workpackage|N'
PROJWBS|Column|review_type|string(255)|Indicates the type of review|
PROJWBS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJWBS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJWBS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJWBS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJWBS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJWBS|Column|delete_date|date|Deleted date. Client maintained.|
PROJWBSX|Column|id|string(255)||
PROJWBSX|Column|lastsummarizeddate|date||
PROJWBSX|Column|plannedstartdate|date||
PROJWBSX|Column|totalfunding|number||
PROJWBSX|Column|currentbudget|number||
PROJWBSX|Column|currentvariance|number||
PROJWBSX|Column|distributedcurrentbudget|number||
PROJWBSX|Column|finishdate|date||
PROJWBSX|Column|forecastfinishdate|date||
PROJWBSX|Column|forecaststartdate|date||
PROJWBSX|Column|fullname|string(2000)||
PROJWBSX|Column|fullsequence|string(2000)||
PROJWBSX|Column|obsname|string(255)||
PROJWBSX|Column|projectid|string(255)||
PROJWBSX|Column|proposedbudget|number||
PROJWBSX|Column|startdate|date||
PROJWBSX|Column|sumaccountingvarbylaborunits|number||
PROJWBSX|Column|sumaccountingvariancebycost|number||
PROJWBSX|Column|sumactthisperiodmaterialcost|number||
PROJWBSX|Column|sumactthisperiodnonlaborcost|number||
PROJWBSX|Column|sumactthisperiodnonlaborunits|number||
PROJWBSX|Column|sumactualthisperiodlaborcost|number||
PROJWBSX|Column|sumactualthisperiodlaborunits|number||
PROJWBSX|Column|sumatcompletionmaterialcost|number||
PROJWBSX|Column|sumatcompletionnonlaborcost|number||
PROJWBSX|Column|sumatcompletionnonlaborunits|number||
PROJWBSX|Column|sumatcompletiontotalcostvar|number||
PROJWBSX|Column|sumbaselinecompactivitycount|number||
PROJWBSX|Column|sumbaselinenotstartedactcnt|number||
PROJWBSX|Column|sumblinprogressactivitycount|number||
PROJWBSX|Column|sumbudgetatcmpbylaborunits|number||
PROJWBSX|Column|sumbudgetatcompletionbycost|number||
PROJWBSX|Column|sumcostperfindexbycost|number||
PROJWBSX|Column|sumcostperfindexbylaborunits|number||
PROJWBSX|Column|sumcostvariancebylaborunits|number||
PROJWBSX|Column|sumcostvarindexbylaborunits|number||
PROJWBSX|Column|sumdurationpercentofplanned|number||
PROJWBSX|Column|sumeacbycost|number||
PROJWBSX|Column|sumeacbylaborunits|number||
PROJWBSX|Column|sumeachighpctbylaborunits|number||
PROJWBSX|Column|sumeaclowpctbylaborunits|number||
PROJWBSX|Column|sumetcbycost|number||
PROJWBSX|Column|sumetcbylaborunits|number||
PROJWBSX|Column|sumexpensecostpctcomplete|number||
PROJWBSX|Column|sumlaborcostpercentcomplete|number||
PROJWBSX|Column|sumlaborunitspercentcomplete|number||
PROJWBSX|Column|sumactivitycount|number||
PROJWBSX|Column|sumactualduration|number||
PROJWBSX|Column|sumactualexpensecost|number||
PROJWBSX|Column|sumactualfinishdate|date||
PROJWBSX|Column|summaxactualfinishdate|date||
PROJWBSX|Column|summaxrestartdate|date||
PROJWBSX|Column|sumactuallaborcost|number||
PROJWBSX|Column|sumactuallaborunits|number||
PROJWBSX|Column|sumactualmaterialcost|number||
PROJWBSX|Column|sumactualnonlaborcost|number||
PROJWBSX|Column|sumactualnonlaborunits|number||
PROJWBSX|Column|sumactualstartdate|date||
PROJWBSX|Column|sumactualthisperiodcost|number||
PROJWBSX|Column|sumactualtotalcost|number||
PROJWBSX|Column|sumactualvaluebycost|number||
PROJWBSX|Column|sumactualvaluebylaborunits|number||
PROJWBSX|Column|sumatcompletionduration|number||
PROJWBSX|Column|sumatcompletionexpensecost|number||
PROJWBSX|Column|sumatcompletionlaborcost|number||
PROJWBSX|Column|sumatcompletionlaborunits|number||
PROJWBSX|Column|sumatcompletiontotalcost|number||
PROJWBSX|Column|sumbaselineduration|number||
PROJWBSX|Column|sumbaselineexpensecost|number||
PROJWBSX|Column|sumbaselinefinishdate|date||
PROJWBSX|Column|sumbaselinelaborcost|number||
PROJWBSX|Column|sumbaselinelaborunits|number||
PROJWBSX|Column|sumbaselinematerialcost|number||
PROJWBSX|Column|sumbaselinenonlaborcost|number||
PROJWBSX|Column|sumbaselinenonlaborunits|number||
PROJWBSX|Column|sumbaselinestartdate|date||
PROJWBSX|Column|sumbaselinetotalcost|number||
PROJWBSX|Column|sumcompletedactivitycount|number||
PROJWBSX|Column|sumcostpercentcomplete|number||
PROJWBSX|Column|sumcostpercentofplanned|number||
PROJWBSX|Column|sumcostvariancebycost|number||
PROJWBSX|Column|sumcostvarianceindex|number||
PROJWBSX|Column|sumcostvarianceindexbycost|number||
PROJWBSX|Column|sumdurationpercentcomplete|number||
PROJWBSX|Column|sumdurationvariance|number||
PROJWBSX|Column|sumearnedvaluebycost|number||
PROJWBSX|Column|sumearnedvaluebylaborunits|number||
PROJWBSX|Column|sumexpensecostvariance|number||
PROJWBSX|Column|sumfinishdatevariance|number||
PROJWBSX|Column|suminprogressactivitycount|number||
PROJWBSX|Column|sumlaborcostvariance|number||
PROJWBSX|Column|sumlaborunitsvariance|number||
PROJWBSX|Column|summaterialcostvariance|number||
PROJWBSX|Column|sumnonlaborcostvariance|number||
PROJWBSX|Column|sumnonlaborunitsvariance|number||
PROJWBSX|Column|sumnotstartedactivitycount|number||
PROJWBSX|Column|sumplannedvaluebycost|number||
PROJWBSX|Column|sumprogressfinishdate|date||
PROJWBSX|Column|sumremainingduration|number||
PROJWBSX|Column|sumremainingexpensecost|number||
PROJWBSX|Column|sumremainingfinishdate|date||
PROJWBSX|Column|sumremaininglaborcost|number||
PROJWBSX|Column|sumremaininglaborunits|number||
PROJWBSX|Column|sumremainingmaterialcost|number||
PROJWBSX|Column|sumremainingnonlaborcost|number||
PROJWBSX|Column|sumremainingnonlaborunits|number||
PROJWBSX|Column|sumremainingstartdate|date||
PROJWBSX|Column|sumremainingtotalcost|number||
PROJWBSX|Column|sumschedulepercentcomplete|number||
PROJWBSX|Column|sumperformancepercentcomplete|number||
PROJWBSX|Column|sumschedulevariancebycost|number||
PROJWBSX|Column|sumschedulevarianceindex|number||
PROJWBSX|Column|sumstartdatevariance|number||
PROJWBSX|Column|sumtotalcostvariance|number||
PROJWBSX|Column|sumtotalfloat|number||
PROJWBSX|Column|sumunitspercentcomplete|number||
PROJWBSX|Column|summaterialcostpctcomplete|number||
PROJWBSX|Column|sumnonlaborcostpctcomplete|number||
PROJWBSX|Column|sumnonlaborunitspctcomplete|number||
PROJWBSX|Column|sumperfpctcmpbylaborunits|number||
PROJWBSX|Column|sumplannedvaluebylaborunits|number||
PROJWBSX|Column|sumschdpctcmpbylaborunits|number||
PROJWBSX|Column|sumschdperfindexbylaborunits|number||
PROJWBSX|Column|sumschdvariancebylaborunits|number||
PROJWBSX|Column|sumschdvarianceindexbycost|number||
PROJWBSX|Column|sumschdvarindexbylaborunits|number||
PROJWBSX|Column|sumscheduleperfindexbycost|number||
PROJWBSX|Column|sumtocompleteperfindexbycost|number||
PROJWBSX|Column|sumvaratcmpbylaborunits|number||
PROJWBSX|Column|sumearlystartdate|date||
PROJWBSX|Column|sumearlyenddate|date||
PROJWBSX|Column|sumlatestartdate|date||
PROJWBSX|Column|sumlateenddate|date||
PROJWBSX|Column|summaxcalendarid|number||
PROJWBSX|Column|summincalendarid|number||
PROJWBSX|Column|totalbenefitplan|number||
PROJWBSX|Column|totalbenefitplantally|number||
PROJWBSX|Column|totalspendingplan|number||
PROJWBSX|Column|totalspendingplantally|number||
PROJWBSX|Column|unallocatedbudget|number||
PROJWBSX|Column|undistributedcurrentvariance|number||
PROJWBSX|Column|sumactualprogressdate|date||
PROJWBSX|Column|sumplannedstartdate|date||
PROJWBSX|Column|sumplannedfinishdate|date||
PROJWBSX|Column|sumplannedduration|number||
PROJWBSX|Column|sumplannedlaborunits|number||
PROJWBSX|Column|sumplannednonlaborunits|number||
PROJWBSX|Column|sumplannedlaborcost|number||
PROJWBSX|Column|sumplannednonlaborcost|number||
PROJWBSX|Column|sumplannedexpensecost|number||
PROJWBSX|Column|sumplannedmaterialcost|number||
PROJWBSX|Column|sumplannedtotalcost|number||
PROJWBSX|Column|create_date|date||sysdate
PROJWBSX|Column|update_date|date||sysdate
PROJWBSX|Column|update_dim_hash|number||0
PROJWBSX|Column|update_dim_date|date||sysdate
PROJWSRPT|Column|rpt_id|integer|FK to RPT table - identifies the report|
PROJWSRPT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
PROJWSRPT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PROJWSRPT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PROJWSRPT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PROJWSRPT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PROJWSRPT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PROJWSRPT|Column|delete_date|date|Deleted date. Client maintained.|
PRPFOLIO|Column|pfolio_id|integer|FK to PFOLIO table - identifies the manual project portfolio|
PRPFOLIO|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
PRPFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PRPFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PRPFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PRPFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PRPFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PRPFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
PUBUSER|Column|public_group_id|integer|Unique ID for private user and the public group which uses it (matches INI file)|
PUBUSER|Column|private_db_user_name|string(255)|Database username used to connect with update privileges|
PUBUSER|Column|private_db_passwd|string(255)|Encoded database password used to connect with update privileges|
PXJOBRUN|Column|jobrun_id|integer||
PXJOBRUN|Column|job_type|string(20)||
PXJOBRUN|Column|job_type_key|string(255)||
PXJOBRUN|Column|job_name|string(255)||
PXJOBRUN|Column|user_id|integer||
PXJOBRUN|Column|run_start_date|date||
PXJOBRUN|Column|run_end_date|date||
PXJOBRUN|Column|run_duration|integer||
PXJOBRUN|Column|status_code|string(20)||
PXJOBRUN|Column|recur_data|string(255)||
PXJOBRUN|Column|recur_type|string(20)||
PXJOBRUN|Column|submitted_date|date||
PXJOBRUN|Column|last_error_descr|string(255)||
PXJOBRUN|Column|jab_data|blob||
PXJOBRUN|Column|worker_host|string(50)||
PXJOBRUN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
PXJOBRUN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
PXJOBRUN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
PXJOBRUN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
PXJOBRUN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
PXJOBRUN|Column|delete_date|date|Deleted date. Client maintained.|
QUERYLIB|Column|query_lib_id|integer|PK for QUERYLIB table|
QUERYLIB|Column|app_name|string(25)|Application Name|
QUERYLIB|Column|core_flag|string(1)|Flag for Primavera query or customer query|
QUERYLIB|Column|match_sql|string(4000)|Tokenized sql for matching|
QUERYLIB|Column|hints|string(4000)|Oracle Hints|
QUERYLIB|Column|replacement_sql|string(4000)|Replaced Sql|
QUERYLIB|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
QUERYLIB|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
QUERYLIB|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
QUERYLIB|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
QUERYLIB|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
QUERYLIB|Column|delete_date|date|Deleted date. Client maintained.|
RCATTYPE|Column|rsrc_catg_type_id|integer|FK to RCATTYPE table - identifies the resource code type|
RCATTYPE|Column|seq_num|integer|Sequence number for sorting|
RCATTYPE|Column|rsrc_catg_short_len|integer|Max length of resource code value|
RCATTYPE|Column|rsrc_catg_type|string(40)|Resource code type|
RCATTYPE|Column|super_flag|string(1)|Indicates that this resource code type is a super code.|N'
RCATTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RCATTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RCATTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RCATTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RCATTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RCATTYPE|Column|delete_date|date|Deleted date. Client maintained.|
RCATVAL|Column|rsrc_catg_id|integer|FK to RCATVAL table - identifies the resource code value|
RCATVAL|Column|rsrc_catg_type_id|integer|FK to RCATTYPE table - identifies the resource code type|
RCATVAL|Column|seq_num|integer|Sequence number for sorting|
RCATVAL|Column|rsrc_catg_short_name|string(32)|Resource code value|
RCATVAL|Column|rsrc_catg_name|string(100)|Resource code description|
RCATVAL|Column|parent_rsrc_catg_id|integer|FK to RCATVAL table - identifies the parent resource code value|
RCATVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RCATVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RCATVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RCATVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RCATVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RCATVAL|Column|delete_date|date|Deleted date. Client maintained.|
RCATVALX|Column|rsrc_catg_id|integer||
RCATVALX|Column|codetypename|string(255)||
RCATVALX|Column|issecurecode|string(1)||
RCATVALX|Column|create_date|date||sysdate
RCATVALX|Column|update_date|date||sysdate
REFRDEL|Column|delete_date|date|Timestamp for delete.|sysdate
REFRDEL|Column|table_name|string(30)|Name of table for delete operation.|
REFRDEL|Column|pk1|string(255)|Generic PK value for table.|
REFRDEL|Column|pk2|string(255)|Second PK value for composite keys.|
REFRDEL|Column|pk3|string(255)|Third PK value for composite keys.|
REFRDEL|Column|pk4|string(255)|Fourth PK value for composite keys.|
REFRDEL|Column|proj_id|integer|Project ID|
REITTYPE|Column|related_item_type_id|integer|Unique ID|
REITTYPE|Column|related_item|string(32)|Name of the RELITEM type|
REITTYPE|Column|table_name|string(30)|Local Table Name. Null for iManage tables.|
REITTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
REITTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
REITTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
REITTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
REITTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
REITTYPE|Column|delete_date|date|Deleted date. Client maintained.|
RELEASE|Column|release_id|integer|Identifies release|
RELEASE|Column|release_name|string(60)|Release Name|
RELEASE|Column|start_date|date|Identifies start date|
RELEASE|Column|release_theme|string(255)|Theme for the release|
RELEASE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RELEASE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RELEASE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RELEASE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RELEASE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RELEASE|Column|delete_date|date|Deleted date. Client maintained.|
RELITEMS|Column|item_type_id|integer|FK to REITTYPE|
RELITEMS|Column|fk_id|integer|Generic, unconstrained FK|
RELITEMS|Column|related_item_type_id|integer|FK to REITTYPE|
RELITEMS|Column|related_fk_id|integer|Generic, unconstrained FK|
RELITEMS|Column|proj_id|integer|FK to Project table|
RELITEMS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RELITEMS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RELITEMS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RELITEMS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RELITEMS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RELITEMS|Column|delete_date|date|Deleted date. Client maintained.|
RELITER|Column|release_id|integer|Release FK|
RELITER|Column|iteration_id|integer|Iteration FK|
RELITER|Column|proj_id|integer|Project FK|
RELITER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RELITER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RELITER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RELITER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RELITER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RELITER|Column|delete_date|date|Deleted date. Client maintained.|
RELPROJ|Column|release_id|integer|Release FK|
RELPROJ|Column|proj_id|integer|Project FK|
RELPROJ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RELPROJ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RELPROJ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RELPROJ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RELPROJ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RELPROJ|Column|delete_date|date|Deleted date. Client maintained.|
REPORTDATE|Column|datename|integer||
REPORTDATE|Column|daydate|date||
REPORTDATE|Column|dayname|string(20)||
REPORTDATE|Column|dayofmonth|integer||
REPORTDATE|Column|dayofyear|integer||
REPORTDATE|Column|ordinaldayofmonth|string(4)||
REPORTDATE|Column|ordinaldayofyear|string(5)||
REPORTDATE|Column|weekbegindate|date||
REPORTDATE|Column|dayofweek|integer||
REPORTDATE|Column|weeknumber|integer||
REPORTDATE|Column|monthnumber|integer||
REPORTDATE|Column|monthname|string(10)||
REPORTDATE|Column|monthshortname|string(5)||
REPORTDATE|Column|monthenddate|date||
REPORTDATE|Column|daysinmonth|integer||
REPORTDATE|Column|yearmonth|integer||
REPORTDATE|Column|quarternumber|integer||
REPORTDATE|Column|quartername|string(6)||
REPORTDATE|Column|year|integer||
REPORTDATE|Column|etlprocess|date||
REPORTDATE|Column|etluser|string(255)||
REPORTTIME|Column|civiliantime|string(5)||
REPORTTIME|Column|militarytime|string(4)||
REPORTTIME|Column|twochar|string(2)||
REPORTTIME|Column|timename|string(2)||
REPORTTIME|Column|timeofday|integer||
REPORTTIME|Column|etlprocess|date||
REPORTTIME|Column|etluser|string(255)||
RESOURCEASSIGNMENTCBSSPREAD|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RESOURCEASSIGNMENTCBSSPREAD|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RESOURCEASSIGNMENTCBSSPREAD|Column|cbs_id|integer|FK to CBS table - identifies the cbs|
RESOURCEASSIGNMENTCBSSPREAD|Column|spread_date|date|Start Date|
RESOURCEASSIGNMENTCBSSPREAD|Column|target_start_date|date|Planned Start Date|
RESOURCEASSIGNMENTCBSSPREAD|Column|target_end_date|date|Planned End date|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_start_date|date|Actual Start Date|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_end_date|date|Actual End date|
RESOURCEASSIGNMENTCBSSPREAD|Column|restart_date|date|Remaining Early Start|
RESOURCEASSIGNMENTCBSSPREAD|Column|reend_date|date|Remaning Early Finish|
RESOURCEASSIGNMENTCBSSPREAD|Column|target_qty|double(22,6)|Planned units|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_qty|double(22,6)|Actual units|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_this_per_qty|double(22,6)|Actual period units|
RESOURCEASSIGNMENTCBSSPREAD|Column|remain_qty|double(22,6)|Remaning units|
RESOURCEASSIGNMENTCBSSPREAD|Column|total_qty|double(22,6)|At Completion units|
RESOURCEASSIGNMENTCBSSPREAD|Column|total_period_qty|double(22,6)|At completion period units|
RESOURCEASSIGNMENTCBSSPREAD|Column|target_cost|double(22,6)|Planned Cost|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_cost|double(22,6)|Actual cost|
RESOURCEASSIGNMENTCBSSPREAD|Column|act_this_period_cost|double(22,6)|Actual Period cost|
RESOURCEASSIGNMENTCBSSPREAD|Column|remain_cost|double(22,6)|Remaining cost|
RESOURCEASSIGNMENTCBSSPREAD|Column|total_cost|double(22,6)|At completion cost|
RESOURCEASSIGNMENTCBSSPREAD|Column|total_period_cost|double(22,6)|At completion period cost|
RESOURCEASSIGNMENTSPREAD|Column|resourceassignmentobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|startdate|date||
RESOURCEASSIGNMENTSPREAD|Column|enddate|date||
RESOURCEASSIGNMENTSPREAD|Column|resourceobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|roleobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|activityobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|wbsobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|projectobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|costaccountobjectid|integer||
RESOURCEASSIGNMENTSPREAD|Column|actualregularunits|number||
RESOURCEASSIGNMENTSPREAD|Column|actualovertimeunits|number||
RESOURCEASSIGNMENTSPREAD|Column|actualunits|number||
RESOURCEASSIGNMENTSPREAD|Column|atcompletionunits|number||
RESOURCEASSIGNMENTSPREAD|Column|plannedunits|number||
RESOURCEASSIGNMENTSPREAD|Column|remainingunits|number||
RESOURCEASSIGNMENTSPREAD|Column|remaininglateunits|number||
RESOURCEASSIGNMENTSPREAD|Column|staffedremainingunits|number||
RESOURCEASSIGNMENTSPREAD|Column|staffedremaininglateunits|number||
RESOURCEASSIGNMENTSPREAD|Column|unstaffedremainingunits|number||
RESOURCEASSIGNMENTSPREAD|Column|unstaffedremaininglateunits|number||
RESOURCEASSIGNMENTSPREAD|Column|actualregularcost|number||
RESOURCEASSIGNMENTSPREAD|Column|actualovertimecost|number||
RESOURCEASSIGNMENTSPREAD|Column|actualcost|number||
RESOURCEASSIGNMENTSPREAD|Column|atcompletioncost|number||
RESOURCEASSIGNMENTSPREAD|Column|plannedcost|number||
RESOURCEASSIGNMENTSPREAD|Column|remainingcost|number||
RESOURCEASSIGNMENTSPREAD|Column|remaininglatecost|number||
RESOURCEASSIGNMENTSPREAD|Column|staffedremainingcost|number||
RESOURCEASSIGNMENTSPREAD|Column|staffedremaininglatecost|number||
RESOURCEASSIGNMENTSPREAD|Column|unstaffedremainingcost|number||
RESOURCEASSIGNMENTSPREAD|Column|unstaffedremaininglatecost|number||
RESOURCEASSIGNMENTSPREAD|Column|update_date|date|Audit field|sysdate
RESOURCECODEHIERARCHY|Column|codetypeobjectid|integer||
RESOURCECODEHIERARCHY|Column|codetypename|string(40)||
RESOURCECODEHIERARCHY|Column|codetypesequencenumber|integer||
RESOURCECODEHIERARCHY|Column|codetypeissecure|string(1)||
RESOURCECODEHIERARCHY|Column|parentcodevalueobjectid|integer||
RESOURCECODEHIERARCHY|Column|parentcodevaluename|string(100)||
RESOURCECODEHIERARCHY|Column|parentcodevalueshortname|string(32)||
RESOURCECODEHIERARCHY|Column|parentcodevaluesequencenumber|integer||
RESOURCECODEHIERARCHY|Column|childcodevalueobjectid|integer||
RESOURCECODEHIERARCHY|Column|childcodevaluename|string(100)||
RESOURCECODEHIERARCHY|Column|childcodevalueshortname|string(32)||
RESOURCECODEHIERARCHY|Column|childcodevaluesequencenumber|integer||
RESOURCECODEHIERARCHY|Column|parentlevelsbelowroot|integer||
RESOURCECODEHIERARCHY|Column|childlevelsbelowroot|integer||
RESOURCECODEHIERARCHY|Column|levelsbetween|integer||
RESOURCECODEHIERARCHY|Column|childhaschildren|string(1)||
RESOURCECODEHIERARCHY|Column|fullpathname|string(4000)||
RESOURCEHIERARCHY|Column|parentobjectid|integer||
RESOURCEHIERARCHY|Column|parentsequencenumber|integer||
RESOURCEHIERARCHY|Column|parentname|string(255)||
RESOURCEHIERARCHY|Column|parentid|string(255)||
RESOURCEHIERARCHY|Column|childobjectid|integer||
RESOURCEHIERARCHY|Column|childsequencenumber|integer||
RESOURCEHIERARCHY|Column|childname|string(255)||
RESOURCEHIERARCHY|Column|childid|string(255)||
RESOURCEHIERARCHY|Column|parentlevelsbelowroot|integer||
RESOURCEHIERARCHY|Column|childlevelsbelowroot|integer||
RESOURCEHIERARCHY|Column|levelsbetween|integer||
RESOURCEHIERARCHY|Column|childhaschildren|string(1)||
RESOURCEHIERARCHY|Column|fullpathname|string(4000)||
RESOURCEHIERARCHY|Column|update_date|date|Added field for analytics use|sysdate
RESOURCELIMIT|Column|rsrc_id|integer||
RESOURCELIMIT|Column|startdate|date||
RESOURCELIMIT|Column|enddate|date||
RESOURCELIMIT|Column|limit|number||
RESOURCELIMIT|Column|update_date|date|Audit field|sysdate
RFOLIO|Column|rfolio_id|integer|FK to RFOLIO table - identifies the manual resource portfolio|
RFOLIO|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
RFOLIO|Column|rfolio_name|string(40)|Portfolio Name|
RFOLIO|Column|rfolio_type|string(20)|Portfolio Type - Manual or Automatic. Only manual will be supported for 3.0, but automatic will be supported in the future.|
RFOLIO|Column|rfolio_descr|string(255)|Portfolio Description|
RFOLIO|Column|team_capacity_pct|double(22,2)|Physical pct capacity for team|
RFOLIO|Column|parent_rfolio_id|integer|parent portfolio id|
RFOLIO|Column|rfolio_data|blob|Portfolio data as text string. Contains filter criteria for Auto portfolios|
RFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
RFOLIOX|Column|rfolio_id|integer||
RFOLIOX|Column|username|string(255)||
RFOLIOX|Column|create_date|date||sysdate
RFOLIOX|Column|update_date|date||sysdate
RISK|Column|risk_id|integer|Unique Risk ID|
RISK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISK|Column|id|string(40)|Risk name|
RISK|Column|name|string(200)|Risk title|
RISK|Column|total_cost|double(22,6)|Total Cost|
RISK|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RISK|Column|type|string(10)|Risk type|
RISK|Column|status|string(10)|Risk status|
RISK|Column|category_id|integer|Risk category ID|
RISK|Column|description|string(4000)|Risk Description|
RISK|Column|cause|string(4000)|Risk Cause|
RISK|Column|effect|string(4000)|Risk Effect|
RISK|Column|note|string(4000)|Risk Note|
RISK|Column|identified_by_id|integer|identified by id|
RISK|Column|identified_date|date|date when risk identified|
RISK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISK|Column|delete_date|date|Deleted date. Client maintained.|
RISKCTRL|Column|risk_id|integer|FK to PROJRISK table - identifies the risk|
RISKCTRL|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISKCTRL|Column|risk_control|blob|Risk control text field|
RISKCTRL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKCTRL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKCTRL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKCTRL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKCTRL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKCTRL|Column|delete_date|date|Deleted date. Client maintained.|
RISKIMPACT|Column|risk_id|integer|FK to RISK table - identifies the risk|
RISKIMPACT|Column|scoretype_id|integer|FK to RISKSCRTYP table - identifies the risk score type|
RISKIMPACT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISKIMPACT|Column|threshold_id|integer|threshold id|
RISKIMPACT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKIMPACT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKIMPACT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKIMPACT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKIMPACT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKIMPACT|Column|delete_date|date|Deleted date. Client maintained.|
RISKMIT|Column|mitigation_id|integer|unique identifier|
RISKMIT|Column|id|string(40)|Risk mitigation name|
RISKMIT|Column|response_id|integer|FK to RISKRSPPLN table - identifies the RISK RESPONSE PLAN|
RISKMIT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISKMIT|Column|task_id|integer|FK to TASK table - identifies the task|
RISKMIT|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RISKMIT|Column|name|string(200)|description|
RISKMIT|Column|start_date|date|start date|
RISKMIT|Column|finish_date|date|finish date|
RISKMIT|Column|base_start_date|date|base start date|
RISKMIT|Column|base_finish_date|date|base finish date|
RISKMIT|Column|remaining_cost|double(,6)|remaining cost|
RISKMIT|Column|actual_cost|double(,6)|actual cost|
RISKMIT|Column|budget_cost|double(,6)|budgetcost|
RISKMIT|Column|status|string(10)|status|
RISKMIT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKMIT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKMIT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKMIT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKMIT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKMIT|Column|delete_date|date|Deleted date. Client maintained.|
RISKMITIMP|Column|mitigation_id|integer|FK to RISKMIT table - identifies the RISK MITIGATION|
RISKMITIMP|Column|scoretype_id|integer|FK to RISKSCRTYP table - identifies the RISK score type|
RISKMITIMP|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISKMITIMP|Column|threshold_id|integer|threshold id|
RISKMITIMP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKMITIMP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKMITIMP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKMITIMP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKMITIMP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKMITIMP|Column|delete_date|date|Deleted date. Client maintained.|
RISKMITX|Column|mitigation_id|integer||
RISKMITX|Column|score|integer||
RISKMITX|Column|scoretext|string(40)||
RISKMITX|Column|scorecolor|string(8)||
RISKMITX|Column|physicalstartdate|date||
RISKMITX|Column|physicalfinishdate|date||
RISKMITX|Column|physicalbasestartdate|date||
RISKMITX|Column|physicalbasefinishdate|date||
RISKMITX|Column|remainingcost|double(,6)||
RISKMITX|Column|actualcost|double(,6)||
RISKMITX|Column|plannedcost|double(,6)||
RISKMITX|Column|create_date|date||sysdate
RISKMITX|Column|update_date|date||sysdate
RISKMTXSCR|Column|score_id|integer|Unique score id|
RISKMTXSCR|Column|matrix_id|integer|FK to RISKSCRMTX table - identifies the RISK SCORE MATRIX|
RISKMTXSCR|Column|probability_threshold_level|integer|probability threshold id|
RISKMTXSCR|Column|severity1|integer|Severity 1|
RISKMTXSCR|Column|severity1label|string(40)|Severity Label 1|
RISKMTXSCR|Column|severity2|integer|Severity 2|
RISKMTXSCR|Column|severity2label|string(40)|Severity Label 2|
RISKMTXSCR|Column|severity3|integer|Severity 3|
RISKMTXSCR|Column|severity3label|string(40)|Severity Label 3|
RISKMTXSCR|Column|severity4|integer|Severity 4|
RISKMTXSCR|Column|severity4label|string(40)|Severity Label 4|
RISKMTXSCR|Column|severity5|integer|Severity 5|
RISKMTXSCR|Column|severity5label|string(40)|Severity Label 5|
RISKMTXSCR|Column|severity6|integer|Severity 6|
RISKMTXSCR|Column|severity6label|string(40)|Severity Label 6|
RISKMTXSCR|Column|severity7|integer|Severity 7|
RISKMTXSCR|Column|severity7label|string(40)|Severity Label 7|
RISKMTXSCR|Column|severity8|integer|Severity 8|
RISKMTXSCR|Column|severity8label|string(40)|Severity Label 8|
RISKMTXSCR|Column|severity9|integer|Severity 9|
RISKMTXSCR|Column|severity9label|string(40)|Severity Label 9|
RISKMTXSCR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKMTXSCR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKMTXSCR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKMTXSCR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKMTXSCR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKMTXSCR|Column|delete_date|date|Deleted date. Client maintained.|
RISKRSPPLN|Column|response_id|integer|unique identifier|
RISKRSPPLN|Column|id|string(40)|Risk response plan name|
RISKRSPPLN|Column|risk_id|integer|FK to RISK table - identifies the risk|
RISKRSPPLN|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RISKRSPPLN|Column|name|string(200)|title|
RISKRSPPLN|Column|used|character|use|
RISKRSPPLN|Column|type|string(10)|type|
RISKRSPPLN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKRSPPLN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKRSPPLN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKRSPPLN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKRSPPLN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKRSPPLN|Column|delete_date|date|Deleted date. Client maintained.|
RISKRSPPLNX|Column|response_id|integer||
RISKRSPPLNX|Column|actualcost|double(13,6)||
RISKRSPPLNX|Column|remainingcost|double(13,6)||
RISKRSPPLNX|Column|plannedcost|double(13,6)||
RISKRSPPLNX|Column|startdate|date||
RISKRSPPLNX|Column|finishdate|date||
RISKRSPPLNX|Column|plannedstartdate|date||
RISKRSPPLNX|Column|plannedfinishdate|date||
RISKRSPPLNX|Column|score|integer||
RISKRSPPLNX|Column|scoretext|string(40)||
RISKRSPPLNX|Column|scorecolor|string(8)||
RISKRSPPLNX|Column|create_date|date||sysdate
RISKRSPPLNX|Column|update_date|date||sysdate
RISKSCRMTX|Column|matrix_id|integer|Unique Risk score matrix ID|
RISKSCRMTX|Column|name|string(40)|Risk score matrix name|
RISKSCRMTX|Column|description|string(4000)|Risk score matrix description|
RISKSCRMTX|Column|method|string(10)|Risk score matrix method|
RISKSCRMTX|Column|impact_levels|integer|impact id|
RISKSCRMTX|Column|probability_levels|integer|probability levels|
RISKSCRMTX|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKSCRMTX|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKSCRMTX|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKSCRMTX|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKSCRMTX|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKSCRMTX|Column|delete_date|date|Deleted date. Client maintained.|
RISKSCRTHR|Column|threshold_id|integer|Unique Risk score threshold ID|
RISKSCRTHR|Column|scoretype_id|integer|FK to RISKSCRTYP table - identifies the risk score type|
RISKSCRTHR|Column|short_name|string(10)|short name|
RISKSCRTHR|Column|full_name|string(40)|full name|
RISKSCRTHR|Column|color|character|color|
RISKSCRTHR|Column|lvl|integer|level|
RISKSCRTHR|Column|value|string(100)|value|
RISKSCRTHR|Column|probability_value|double(,6)|probability value|
RISKSCRTHR|Column|tolerance_value|integer|tolerance value|
RISKSCRTHR|Column|schedule_value|double(,6)|schedule value|
RISKSCRTHR|Column|cost_value|double(,6)|costvalue|
RISKSCRTHR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKSCRTHR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKSCRTHR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKSCRTHR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKSCRTHR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKSCRTHR|Column|delete_date|date|Deleted date. Client maintained.|
RISKSCRTYP|Column|scoretype_id|integer|Unique Risk score typeID|
RISKSCRTYP|Column|name|string(40)|Risk score type name|
RISKSCRTYP|Column|type|string(10)|Risk score type|
RISKSCRTYP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKSCRTYP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKSCRTYP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKSCRTYP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKSCRTYP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKSCRTYP|Column|delete_date|date|Deleted date. Client maintained.|
RISKTYPE|Column|risk_type_id|integer|Unique ID|
RISKTYPE|Column|seq_num|integer|Sequence number for sorting|
RISKTYPE|Column|risk_type|string(40)|Risk type|
RISKTYPE|Column|parent_risk_type_id|integer|parent risk type id|
RISKTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RISKTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RISKTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RISKTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RISKTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RISKTYPE|Column|delete_date|date|Deleted date. Client maintained.|
RISKX|Column|risk_id|integer||
RISKX|Column|score|integer||
RISKX|Column|scoretext|string(40)||
RISKX|Column|scorecolor|string(8)||
RISKX|Column|exposure|number||
RISKX|Column|identifiedbyresourceid|string(255)||
RISKX|Column|identifiedbyresourcename|string(255)||
RISKX|Column|exposurestartdate|date||
RISKX|Column|exposurefinishdate|date||
RISKX|Column|create_date|date||sysdate
RISKX|Column|update_date|date||sysdate
RLFOLIO|Column|rlfolio_id|integer|FK to RLFOLIO table - identifies the manual role team|
RLFOLIO|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
RLFOLIO|Column|rlfolio_name|string(40)|Role team name|
RLFOLIO|Column|rlfolio_type|string(20)|Role team type - Manual or Automatic|
RLFOLIO|Column|rlfolio_descr|string(255)|Role team description|
RLFOLIO|Column|rlfolio_data|blob|Filter criteria for auto teams|
RLFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RLFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RLFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RLFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RLFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RLFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
RLFOLIOX|Column|rlfolio_id|integer||
RLFOLIOX|Column|username|string(255)||
RLFOLIOX|Column|create_date|date||sysdate
RLFOLIOX|Column|update_date|date||sysdate
ROLECATTYPE|Column|role_catg_type_id|integer|FK to ROLECATTYPE table - identifies the role code type|
ROLECATTYPE|Column|seq_num|integer|Sequence number for sorting|
ROLECATTYPE|Column|role_catg_short_len|integer|Max length of role code value|
ROLECATTYPE|Column|role_catg_type|string(60)|Role code type|
ROLECATTYPE|Column|super_flag|string(1)|Indicates that this role code type is a super code.|N'
ROLECATTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLECATTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLECATTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLECATTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLECATTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLECATTYPE|Column|delete_date|date|Deleted date. Client maintained.|
ROLECATVAL|Column|role_catg_id|integer|FK to ROLECATVAL table - identifies the role code value|
ROLECATVAL|Column|role_catg_type_id|integer|FK to ROLECATVAL table - identifies the role code type|
ROLECATVAL|Column|seq_num|integer|Sequence number for sorting|
ROLECATVAL|Column|role_catg_short_name|string(60)|Role code value|
ROLECATVAL|Column|role_catg_name|string(100)|Role code description|
ROLECATVAL|Column|parent_role_catg_id|integer|FK to ROLECATVAL table - identifies the parent role code value|
ROLECATVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLECATVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLECATVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLECATVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLECATVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLECATVAL|Column|delete_date|date|Deleted date. Client maintained.|
ROLECATVALX|Column|role_catg_id|integer||
ROLECATVALX|Column|codetypename|string(255)||
ROLECATVALX|Column|issecurecode|string(1)||
ROLECATVALX|Column|create_date|date||sysdate
ROLECATVALX|Column|update_date|date||sysdate
ROLECODEHIERARCHY|Column|codetypeobjectid|integer||
ROLECODEHIERARCHY|Column|codetypename|string(60)||
ROLECODEHIERARCHY|Column|codetypesequencenumber|integer||
ROLECODEHIERARCHY|Column|codetypeissecure|string(1)||
ROLECODEHIERARCHY|Column|parentcodevalueobjectid|integer||
ROLECODEHIERARCHY|Column|parentcodevaluename|string(100)||
ROLECODEHIERARCHY|Column|parentcodevalueshortname|string(60)||
ROLECODEHIERARCHY|Column|parentcodevaluesequencenumber|integer||
ROLECODEHIERARCHY|Column|childcodevalueobjectid|integer||
ROLECODEHIERARCHY|Column|childcodevaluename|string(100)||
ROLECODEHIERARCHY|Column|childcodevalueshortname|string(60)||
ROLECODEHIERARCHY|Column|childcodevaluesequencenumber|integer||
ROLECODEHIERARCHY|Column|parentlevelsbelowroot|integer||
ROLECODEHIERARCHY|Column|childlevelsbelowroot|integer||
ROLECODEHIERARCHY|Column|levelsbetween|integer||
ROLECODEHIERARCHY|Column|childhaschildren|string(1)||
ROLECODEHIERARCHY|Column|fullpathname|string(4000)||
ROLELIMIT|Column|rolelimit_id|integer|PK|
ROLELIMIT|Column|role_id|integer|FK to ROLES table - identifies the role|
ROLELIMIT|Column|start_date|date|Start date|
ROLELIMIT|Column|max_qty_per_hr|double(22,8)|Maximum units per time (hours per hour)|
ROLELIMIT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLELIMIT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLELIMIT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLELIMIT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLELIMIT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLELIMIT|Column|delete_date|date|Deleted date. Client maintained.|
ROLERATE|Column|role_rate_id|integer|Unique ID|
ROLERATE|Column|role_id|integer|FK to RSRC table - identifies the resource|
ROLERATE|Column|start_date|date|start date|sysdate
ROLERATE|Column|max_qty_per_hr|double(22,8)|maximum quantity per time (hours per hour)|1
ROLERATE|Column|cost_per_qty|double(22,8)|Price per time|
ROLERATE|Column|cost_per_qty2|double(22,8)|Multiple resource rates, price / time|
ROLERATE|Column|cost_per_qty3|double(22,8)|Multiple resource rates, price / time|
ROLERATE|Column|cost_per_qty4|double(22,8)|Multiple resource rates, price / time|
ROLERATE|Column|cost_per_qty5|double(22,8)|Multiple resource rates, price / time|
ROLERATE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLERATE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLERATE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLERATE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLERATE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLERATE|Column|delete_date|date|Deleted date. Client maintained.|
ROLERCAT|Column|role_id|integer|FK to ROLES table - identifies the role|
ROLERCAT|Column|role_catg_type_id|integer|FK to ROLECATTYPE table - identifies the role code type|
ROLERCAT|Column|role_catg_id|integer|FK to ROLECATVAL table - identifies the role code value|
ROLERCAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLERCAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLERCAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLERCAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLERCAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLERCAT|Column|delete_date|date|Deleted date. Client maintained.|
ROLERCATX|Column|role_id|integer||
ROLERCATX|Column|role_catg_type_id|integer||
ROLERCATX|Column|rolecodedescription|string(255)||
ROLERCATX|Column|rolecodetypename|string(255)||
ROLERCATX|Column|rolecodevalue|string(255)||
ROLERCATX|Column|roleid|string(255)||
ROLERCATX|Column|rolename|string(255)||
ROLERCATX|Column|issecurecode|string(1)||
ROLERCATX|Column|create_date|date||sysdate
ROLERCATX|Column|update_date|date||sysdate
ROLES|Column|role_id|integer|FK to ROLES table - identifies the role|
ROLES|Column|role_short_name|string(40)|Role code|
ROLES|Column|role_name|string(100)|Role name|
ROLES|Column|seq_num|integer|Sequence number for sorting|
ROLES|Column|parent_role_id|integer|FK to ROLES table - identifies the parent in the role hierarchy|
ROLES|Column|def_cost_qty_link_flag|string(1)|Default Cost Per Qty Link Flag|
ROLES|Column|cost_qty_type|string(24)|Time units for resource price/time (year/month/week/day/hour)|QT_Hour'
ROLES|Column|pobs_id|integer|FK to POBS table|
ROLES|Column|role_descr|blob|Role description|
ROLES|Column|last_sum_date|date|Last resource summarization date|
ROLES|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLES|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLES|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLES|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLES|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLES|Column|delete_date|date|Deleted date. Client maintained.|
ROLFOLIO|Column|rlfolio_id|integer|FK to RLFOLIO table - identifies the manual role team|
ROLFOLIO|Column|role_id|integer|FK to ROLES table - identifies the role|
ROLFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
ROLFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
ROLFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
ROLFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
ROLFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
ROLFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
RPT|Column|rpt_id|integer|FK to RPT table - identifies the report|
RPT|Column|global_flag|string(1)|Identifies users who are also entered in the master consolidation database|N'
RPT|Column|rpt_type|string(12)|Report type - user report or project website report|
RPT|Column|rpt_name|string(80)|Report name|
RPT|Column|rpt_area|string(32)|Report subject area|Unknown'
RPT|Column|rpt_group_id|integer|Unique ID|
RPT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RPT|Column|rpt_state|string(10)|State of the report|
RPT|Column|rpt_data|blob|Report settings stored as a text field|
RPT|Column|last_run_date|date|Last run execution date/time|
RPT|Column|user_id|integer|FK to USERS table - identifies user|
RPT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RPT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RPT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RPT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RPT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RPT|Column|delete_date|date|Deleted date. Client maintained.|
RPTBATCH|Column|rpt_batch_id|integer|FK to RPTBATCH table - identifies the report batch|
RPTBATCH|Column|rpt_batch_name|string(80)||
RPTBATCH|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RPTBATCH|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RPTBATCH|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RPTBATCH|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RPTBATCH|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RPTBATCH|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RPTBATCH|Column|delete_date|date|Deleted date. Client maintained.|
RPTGROUP|Column|rpt_group_id|integer|Unique ID|
RPTGROUP|Column|rpt_group_seq_num|integer|Sequence number for sorting|
RPTGROUP|Column|rpt_group_name|string(80)|Report group name|
RPTGROUP|Column|parent_group_id|integer|FK to RPTGROUP table - identifies the parent report group|
RPTGROUP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RPTGROUP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RPTGROUP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RPTGROUP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RPTGROUP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RPTGROUP|Column|delete_date|date|Deleted date. Client maintained.|
RPTLIST|Column|rpt_batch_id|integer|FK to RPTBATCH table - identifies the report batch|
RPTLIST|Column|rpt_id|integer|FK to RPT table - identifies the report|
RPTLIST|Column|seq_num|integer|Sequence number for sorting|
RPTLIST|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RPTLIST|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RPTLIST|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RPTLIST|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RPTLIST|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RPTLIST|Column|delete_date|date|Deleted date. Client maintained.|
RSRC|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRC|Column|clndr_id|integer|FK to CALENDAR table - identifies the activity calendar|
RSRC|Column|rsrc_seq_num|integer|Sequence number for sorting|
RSRC|Column|timesheet_flag|string(1)|Indicates whether resource fills out a timesheet|Y'
RSRC|Column|active_flag|string(1)|Indicates whether resource is currently active|Y'
RSRC|Column|rsrc_type|string(10)|Resource type Labor, Equipment, or Material|RT_Labor'
RSRC|Column|auto_compute_act_flag|string(1)|Indicates whether to automatically compute actual units based on activity duration completed|N'
RSRC|Column|ot_flag|string(1)|Identifies whether this resource can work overtime|N'
RSRC|Column|def_cost_qty_link_flag|string(1)|Indicates whether costs and quantities are linked by default when assigning resource to activities|N'
RSRC|Column|rsrc_short_name|string(255)|Resource code|
RSRC|Column|rsrc_name|string(255)|Resource name|
RSRC|Column|parent_rsrc_id|integer|FK to RSRC table - identifies the parent resource|
RSRC|Column|xfer_complete_day_cnt|integer|Default time window to access completed activities in Project Satellite|
RSRC|Column|xfer_notstart_day_cnt|integer|Default time window to access not-started activities in Project Satellite|
RSRC|Column|ts_approve_user_id|integer|FK to USER table - identifies the user who is resource manager for time approval|
RSRC|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
RSRC|Column|role_id|integer|FK to ROLES table - identifies the role|
RSRC|Column|curr_id|integer|FK to CURRTYPE table - identifies the user's view currency|1
RSRC|Column|last_checksum|integer|A checksum-like field indicating that resource data has been modified and needs to be re-summarized|
RSRC|Column|shift_id|integer|FK to SHIFT table - identifies the shift|
RSRC|Column|ot_factor|double(22,3)|Multiplier factor to compute overtime price from regular price|
RSRC|Column|def_qty_per_hr|double(22,8)|Default units per time (hours per hour)|
RSRC|Column|guid|string(22)|Global unique ID|
RSRC|Column|cost_qty_type|string(24)|Time units for resource price/time (year/month/week/day/hour)|
RSRC|Column|office_phone|string(32)|User's office phone number|
RSRC|Column|other_phone|string(32)|Resource's other phone number|
RSRC|Column|employee_code|string(40)|Employee code or employee number|
RSRC|Column|rsrc_title_name|string(100)|Resource job title|
RSRC|Column|email_addr|string(255)|Return email address|
RSRC|Column|unit_id|integer|UMeasure ID|
RSRC|Column|pobs_id|integer|FK to POBS table|
RSRC|Column|rsrc_notes|blob|Resource notes|
RSRC|Column|intg_type|string(100)|For Identifying project type as erp or fusion|
RSRC|Column|location_id|integer|Resource Location|
RSRC|Column|last_sum_date|date|Last resource summarization date|
RSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRC|Column|delete_date|date|Deleted date. Client maintained.|
RSRCANDASH|Column|dashboard_id|integer|PK and FK to DASHBOARD TABLE|
RSRCANDASH|Column|rsrcan_view_id|integer|PK,FK to RSRCANVIEW|
RSRCANDASH|Column|seq_num|integer|Sequence Number|
RSRCANDASH|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCANDASH|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCANDASH|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCANDASH|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCANDASH|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCANDASH|Column|delete_date|date|Deleted date. Client maintained.|
RSRCANVIEW|Column|rsrcan_view_id|integer|Unique ID|
RSRCANVIEW|Column|rsrcan_view_name|string(255)|View name|
RSRCANVIEW|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
RSRCANVIEW|Column|rsrcan_view_type|string(20)|Type of view|
RSRCANVIEW|Column|rsrcan_view_data|string(4000)|View parameter values stored as text string|
RSRCANVIEW|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCANVIEW|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCANVIEW|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCANVIEW|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCANVIEW|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCANVIEW|Column|delete_date|date|Deleted date. Client maintained.|
RSRCCURV|Column|curv_id|integer|FK to RSRCCURV table - identifies curve for assignments|
RSRCCURV|Column|curv_name|string(60)|Resource curve name|
RSRCCURV|Column|default_flag|string(1)|ID's default curves which cannot be edited by users|N'
RSRCCURV|Column|curv_data|blob|Contains the 21 curve values, property item|
RSRCCURV|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCCURV|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCCURV|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCCURV|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCCURV|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCCURV|Column|delete_date|date|Deleted date. Client maintained.|
RSRCCURVX|Column|curv_id|integer||
RSRCCURVX|Column|value0|number||
RSRCCURVX|Column|value5|number||
RSRCCURVX|Column|value10|number||
RSRCCURVX|Column|value15|number||
RSRCCURVX|Column|value20|number||
RSRCCURVX|Column|value25|number||
RSRCCURVX|Column|value30|number||
RSRCCURVX|Column|value35|number||
RSRCCURVX|Column|value40|number||
RSRCCURVX|Column|value45|number||
RSRCCURVX|Column|value50|number||
RSRCCURVX|Column|value55|number||
RSRCCURVX|Column|value60|number||
RSRCCURVX|Column|value65|number||
RSRCCURVX|Column|value70|number||
RSRCCURVX|Column|value75|number||
RSRCCURVX|Column|value80|number||
RSRCCURVX|Column|value85|number||
RSRCCURVX|Column|value90|number||
RSRCCURVX|Column|value95|number||
RSRCCURVX|Column|value100|number||
RSRCCURVX|Column|create_date|date||sysdate
RSRCCURVX|Column|update_date|date||sysdate
RSRCHOUR|Column|rsrc_hr_id|integer|Unique ID|
RSRCHOUR|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCHOUR|Column|ts_id|integer|Unique ID|
RSRCHOUR|Column|task_ts_flag|string(1)|Indicates placeholder rows for timesheet tasks, always false for storing hours|N'
RSRCHOUR|Column|taskrsrc_id|integer|Unique ID|
RSRCHOUR|Column|nonwork_type_id|integer|FK to NONWORK table - identifies the overhead code (if overhead activity)|
RSRCHOUR|Column|proj_id|integer|FK to PROJECT table - identifies the project|
RSRCHOUR|Column|pend_hr_cnt|double(22,6)|Count of hours, prior to approval|
RSRCHOUR|Column|hr_cnt|double(22,6)|Count of hours, approved|
RSRCHOUR|Column|pend_ot_hr_cnt|double(22,6)|Count of overtime hours, prior to approval|
RSRCHOUR|Column|ot_hr_cnt|double(22,6)|Count of overtime hours, approved|
RSRCHOUR|Column|work_date|date|Date for resource-timesheet hours|
RSRCHOUR|Column|status_code|string(20)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
RSRCHOUR|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCHOUR|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCHOUR|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCHOUR|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCHOUR|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCHOUR|Column|delete_date|date|Deleted date. Client maintained.|
RSRCHOURX|Column|rsrc_hr_id|integer||
RSRCHOURX|Column|projectid|string(255)||
RSRCHOURX|Column|projectname|string(255)||
RSRCHOURX|Column|resourceid|string(255)||
RSRCHOURX|Column|resourcename|string(255)||
RSRCHOURX|Column|create_date|date||sysdate
RSRCHOURX|Column|update_date|date||sysdate
RSRCLOC|Column|rsrc_loc_id|integer|Unique ID|
RSRCLOC|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCLOC|Column|longitude|number|Longitude - Primary for SQL Server database|
RSRCLOC|Column|latitude|number|Latitude - Primary for SQL Server database|
RSRCLOC|Column|geo_location|geometry|SDO_GEOMETRY field|
RSRCLOC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCLOC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCLOC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCLOC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCLOC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCLOC|Column|delete_date|date|Deleted date. Client maintained.|
RSRCPROP|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCPROP|Column|prop_name|string(20)|Property name|
RSRCPROP|Column|prop_value|string(255)|Property value|
RSRCPROP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCPROP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCPROP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCPROP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCPROP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCPROP|Column|delete_date|date|Deleted date. Client maintained.|
RSRCOVERALLOC|Column|rsrc_id|integer|resource id of RSRCROLEASGNMENTSPREAD table|
RSRCOVERALLOC|Column|role_id|integer|role id of RSRCROLEASGNMENTSPREAD table|
RSRCOVERALLOC|Column|overalloc_date|date|Storing overallocation date.|
RSRCRATE|Column|rsrc_rate_id|integer|Unique ID|
RSRCRATE|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCRATE|Column|start_date|date|Start of time period|
RSRCRATE|Column|shift_period_id|integer|Unique ID|
RSRCRATE|Column|max_qty_per_hr|double(22,8)|Maximum units per time (hours per hour)|
RSRCRATE|Column|cost_per_qty|double(22,8)|Price per time|
RSRCRATE|Column|cost_per_qty2|double(22,8)|Multiple resource rates, price / time|
RSRCRATE|Column|cost_per_qty3|double(22,8)|Multiple resource rates, price / time|
RSRCRATE|Column|cost_per_qty4|double(22,8)|Multiple resource rates, price / time|
RSRCRATE|Column|cost_per_qty5|double(22,8)|Multiple resource rates, price / time|
RSRCRATE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCRATE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCRATE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCRATE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCRATE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCRATE|Column|delete_date|date|Deleted date. Client maintained.|
RSRCRATEX|Column|rsrc_rate_id|integer||
RSRCRATEX|Column|resourceid|string(255)||
RSRCRATEX|Column|resourcename|string(255)||
RSRCRATEX|Column|create_date|date||sysdate
RSRCRATEX|Column|update_date|date||sysdate
RSRCRCAT|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCRCAT|Column|rsrc_catg_type_id|integer|FK to RCATTYPE table - identifies the resource code type|
RSRCRCAT|Column|rsrc_catg_id|integer|FK to RCATVAL table - identifies the resource code value|
RSRCRCAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCRCAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCRCAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCRCAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCRCAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCRCAT|Column|delete_date|date|Deleted date. Client maintained.|
RSRCRCATX|Column|rsrc_id|integer||
RSRCRCATX|Column|rsrc_catg_type_id|integer||
RSRCRCATX|Column|resourcecodedescription|string(255)||
RSRCRCATX|Column|resourcecodetypename|string(255)||
RSRCRCATX|Column|resourcecodevalue|string(255)||
RSRCRCATX|Column|resourceid|string(255)||
RSRCRCATX|Column|resourcename|string(255)||
RSRCRCATX|Column|issecurecode|string(1)||
RSRCRCATX|Column|create_date|date||sysdate
RSRCRCATX|Column|update_date|date||sysdate
RSRCROLE|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRCROLE|Column|role_id|integer|FK to ROLES table - identifies the role|
RSRCROLE|Column|skill_level|integer|Proficiency level|
RSRCROLE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCROLE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCROLE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCROLE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCROLE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCROLE|Column|delete_date|date|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|id|integer|Logicall primary key|
RSRCROLEASGNMENTSPREAD|Column|proj_id|integer|FK referencing Existing project id of Project table|
RSRCROLEASGNMENTSPREAD|Column|rsrc_id|integer|FK referencing Existing resource id of Resource table|
RSRCROLEASGNMENTSPREAD|Column|role_id|integer|FK referencing Existing role id of Role table|
RSRCROLEASGNMENTSPREAD|Column|spread_start_date|date|Spread creation starting date|
RSRCROLEASGNMENTSPREAD|Column|spread_end_date|date|Spread creation ending date|
RSRCROLEASGNMENTSPREAD|Column|plan_start_date|date|Plan start date|
RSRCROLEASGNMENTSPREAD|Column|plan_end_date|date|Plan end date|
RSRCROLEASGNMENTSPREAD|Column|act_start_date|date|Activate start date|
RSRCROLEASGNMENTSPREAD|Column|act_end_date|date|Activate end date|
RSRCROLEASGNMENTSPREAD|Column|rem_start_date|date|Remain start date|
RSRCROLEASGNMENTSPREAD|Column|rem_end_date|date|Remain end date|
RSRCROLEASGNMENTSPREAD|Column|plan_qty|double(22,6)|Plan Quantity|
RSRCROLEASGNMENTSPREAD|Column|staffed_act_qty|double(22,6)|Activate Quantity|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_act_qty|double(22,6)|Activate Quantity|
RSRCROLEASGNMENTSPREAD|Column|act_this_per_qty|double(22,6)|Activate per Quantity|
RSRCROLEASGNMENTSPREAD|Column|staffed_remain_qty|double(22,6)|Remaining Quantity|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_remain_qty|double(22,6)|Remaining Quantity|
RSRCROLEASGNMENTSPREAD|Column|staffed_total_qty|double(22,6)|Total Quantity|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_total_qty|double(22,6)|Total Quantity|
RSRCROLEASGNMENTSPREAD|Column|total_period_qty|double(22,6)|Total periods Quantity|
RSRCROLEASGNMENTSPREAD|Column|plan_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|staffed_act_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_act_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|act_this_period_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|staffed_remain_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_remain_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|staffed_total_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|unstaffed_total_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|total_period_cost|double(22,6)|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|rolledup_record|string(1)|summarized records|N'
RSRCROLEASGNMENTSPREAD|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCROLEASGNMENTSPREAD|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCROLEASGNMENTSPREAD|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCROLEASGNMENTSPREAD|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCROLEASGNMENTSPREAD|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|delete_date|date|Deleted date. Client maintained.|
RSRCROLEASGNMENTSPREAD|Column|overalloc_date|date|Storing overallocation date.|
RSRCROLEX|Column|rsrc_id|integer||
RSRCROLEX|Column|role_id|integer||
RSRCROLEX|Column|proficiency|string(24)||
RSRCROLEX|Column|resourceid|string(255)||
RSRCROLEX|Column|resourcename|string(255)||
RSRCROLEX|Column|roleid|string(255)||
RSRCROLEX|Column|rolename|string(255)||
RSRCROLEX|Column|create_date|date||sysdate
RSRCROLEX|Column|update_date|date||sysdate
RSRCSEC|Column|user_id|integer|FK to USERS|
RSRCSEC|Column|rsrc_id|integer|FK to RSRC|
RSRCSEC|Column|seq_num|integer|Sequence number for sorting|10
RSRCSEC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRCSEC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRCSEC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRCSEC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRCSEC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRCSEC|Column|delete_date|date|Deleted date. Client maintained.|
RSRCX|Column|rsrc_id|integer||
RSRCX|Column|calendarname|string(255)||
RSRCX|Column|currencyid|string(255)||
RSRCX|Column|currencyname|string(255)||
RSRCX|Column|primaryroleid|string(255)||
RSRCX|Column|primaryrolename|string(255)||
RSRCX|Column|timesheetapprovalmanager|string(255)||
RSRCX|Column|username|string(255)||
RSRCX|Column|locationname|string(255)|Name for this location|
RSRCX|Column|create_date|date||sysdate
RSRCX|Column|update_date|date||sysdate
RSRFOLIO|Column|rfolio_id|integer|FK to RFOLIO table - identifies the manual resource portfolio|
RSRFOLIO|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
RSRFOLIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
RSRFOLIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
RSRFOLIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
RSRFOLIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
RSRFOLIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
RSRFOLIO|Column|delete_date|date|Deleted date. Client maintained.|
SAFETYDATE|Column|setting_name|string(30)|Unique name|
SAFETYDATE|Column|setting_value|date||
SCENARIO|Column|scenario_id|integer|PK Scenario id|
SCENARIO|Column|scenario_name|string(255)|Scenario Name|
SCENARIO|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
SCENARIO|Column|table_name|string(30)|Table Name|
SCENARIO|Column|fk_id|integer|FK ID|
SCENARIO|Column|scenario_type|string(30)|Scenario Type|
SCENARIO|Column|view_pref_id|integer|FK to VIEWPREF|
SCENARIO|Column|view_type|string(30)|Type of view|
SCENARIO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SCENARIO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SCENARIO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SCENARIO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SCENARIO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SCENARIO|Column|delete_date|date|Deleted date. Client maintained.|
SCENPROJ|Column|scenario_id|integer|PK and FK to SCENARIO TABLE|
SCENPROJ|Column|proj_id|integer|PK,FK to PROJECT table - identifies project|
SCENPROJ|Column|selected_flag|string(1)|Flag|N'
SCENPROJ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SCENPROJ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SCENPROJ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SCENPROJ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SCENPROJ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SCENPROJ|Column|delete_date|date|Deleted date. Client maintained.|
SCENROLE|Column|scenario_id|integer|PK and FK to SCENARIO TABLE|
SCENROLE|Column|role_id|integer|PK,FK to ROLES table - identifies project|
SCENROLE|Column|selected_flag|string(1)|Flag|N'
SCENROLE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SCENROLE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SCENROLE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SCENROLE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SCENROLE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SCENROLE|Column|delete_date|date|Deleted date. Client maintained.|
SCENUSER|Column|scenario_id|integer|PK and FK to SCENARIO TABLE|
SCENUSER|Column|user_id|integer|PK,FK to USERS table - identifies user who owns the view|
SCENUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SCENUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SCENUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SCENUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SCENUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SCENUSER|Column|delete_date|date|Deleted date. Client maintained.|
SETTINGS|Column|namespace|string(255)|Grouping of parameter|
SETTINGS|Column|setting_name|string(255)|Name of Setting|
SETTINGS|Column|setting_value|string(4000)|Actual Value of setting|
SETTINGS|Column|user_id|integer|User Specific setting|
SETTINGS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SETTINGS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SETTINGS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SETTINGS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SETTINGS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SETTINGS|Column|delete_date|date|Deleted date. Client maintained.|
SETTINGS|Column|setting_id|integer|Unique value for Gateway setting|
SHIFT|Column|shift_id|integer|FK to SHIFT table - identifies the shift|
SHIFT|Column|shift_name|string(60)|Name of shift|
SHIFT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SHIFT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SHIFT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SHIFT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SHIFT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SHIFT|Column|delete_date|date|Deleted date. Client maintained.|
SHIFTPER|Column|shift_period_id|integer|Unique ID|
SHIFTPER|Column|shift_id|integer|FK to SHIFT table - identifies the shift|
SHIFTPER|Column|shift_start_hr_num|double(22,3)|Start of shift work period, in hours from beginning of day|
SHIFTPER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SHIFTPER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SHIFTPER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SHIFTPER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SHIFTPER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SHIFTPER|Column|delete_date|date|Deleted date. Client maintained.|
SNAPGROUP|Column|snap_group_id|integer|Unique ID|
SNAPGROUP|Column|snap_group_name|string(60)|Name of snapshot group|
SNAPGROUP|Column|snap_group_desc|string(255)|Description of snapshot group|
SNAPGROUP|Column|snap_interval|string(20)|snapgroup FK|SG_Weekly'
SNAPGROUP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|sysdate
SNAPGROUP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|SYSTEM'
SNAPGROUP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|sysdate
SNAPGROUP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|SYSTEM'
SNAPGROUP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SNAPGROUP|Column|delete_date|date|Deleted date. Client maintained.|
SNAPPROJ|Column|snap_group_id|integer|Snapshot Group FK|
SNAPPROJ|Column|proj_id|integer|Project FK|
SNAPPROJ|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
SNAPPROJ|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
SNAPPROJ|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
SNAPPROJ|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
SNAPPROJ|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SNAPPROJ|Column|delete_date|date|Deleted date. Client maintained.|
SNAPSHOT|Column|snapshot_id|integer|Unique ID|
SNAPSHOT|Column|snapshot_name|string(60)|Name of snapshot|
SNAPSHOT|Column|snapshot_date|date|Start date for SNAPSHOT|
SNAPSHOT|Column|snap_group_id|integer|snapgroup FK|
SNAPSHOT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|sysdate
SNAPSHOT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|SYSTEM'
SNAPSHOT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|sysdate
SNAPSHOT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|SYSTEM'
SNAPSHOT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
SNAPSHOT|Column|delete_date|date|Deleted date. Client maintained.|
SPIDMAP|Column|spid|integer|Unique ID|
SPIDMAP|Column|user_id|integer|FK to USERS|
SPIDMAP|Column|user_name|string(255)|Identified user name|
SPIDMAP|Column|app_name|string(25)|Idnetified application name|
SPIDMAP|Column|refrdel_project_bypass|integer|bypass field|
SPIDMAP|Column|audit_ext_old|blob|Holder blob for audit information.|
SPIDMAP|Column|audit_ext_new|blob|Holder blob for audit information.|
SUMPROJCOST|Column|proj_id|integer|FK to PROJECT table - identifies the project|
SUMPROJCOST|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
SUMPROJCOST|Column|cost_type_id|integer|FK to COSTTYPE table - identifies the costtype|
SUMPROJCOST|Column|start_date|date|starrt date|
SUMPROJCOST|Column|end_date|date|end date|
SUMPROJCOST|Column|spread_type|string(20)|spread type|
SUMPROJCOST|Column|act_cost|double(23,6)|Actual Cost|
SUMPROJCOST|Column|remain_cost|double(23,6)|Remaining Cost|
SUMPROJCOST|Column|target_cost|double(23,6)|Target Cost|
SUMPROJCOST|Column|total_cost|double(23,6)|Total Cost|
SUMTASK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
SUMTASK|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
SUMTASK|Column|bcwp|double(22,6)|Earned value (total) cost|
SUMTASK|Column|bcws|double(22,6)|Planned value (total) cost|
SUMTASK|Column|eac|double(22,6)|Estimate At Complete (total cost)|
SUMTASK|Column|eac_work_qty|double(22,6)|Estimate At Complete labor units|
SUMTASK|Column|etc|double(22,6)|Estimate To Complete (total cost)|
SUMTASK|Column|etc_work_qty|double(22,6)|Estimate to complete labor units|
SUMTASK|Column|perfm_work_qty|double(22,6)|Earned value labor units|
SUMTASK|Column|sched_work_qty|double(22,6)|Planned value labor units|
SUMTASK|Column|complete_cnt|integer|Actual completed activities|
SUMTASK|Column|active_cnt|integer|Actual in-progress activities|
SUMTASK|Column|notstarted_cnt|integer|Actual not-started activities|
SUMTASK|Column|base_complete_cnt|integer|Baseline completed activities|
SUMTASK|Column|base_active_cnt|integer|Baseline in-progress activities|
SUMTASK|Column|base_notstarted_cnt|integer|Baseline not-started activities|
SUMTASK|Column|act_drtn_hr_cnt|double(22,6)|Actual duration|
SUMTASK|Column|total_drtn_hr_cnt|double(22,6)|At completion duration|
SUMTASK|Column|base_drtn_hr_cnt|double(22,6)|Baseline duration|
SUMTASK|Column|remain_drtn_hr_cnt|double(22,6)|Remaining duration|
SUMTASK|Column|total_float_hr_cnt|double(22,6)|Total float|
SUMTASK|Column|act_end_date|date|Actual finish|
SUMTASK|Column|act_start_date|date|Actual start|
SUMTASK|Column|base_end_date|date|Baseline finish|
SUMTASK|Column|base_start_date|date|Baseline start|
SUMTASK|Column|reend_date|date|Remaining finish|
SUMTASK|Column|restart_date|date|Remaining start|
SUMTASK|Column|act_this_per_work_cost|double(22,6)|Actual this period labor cost|
SUMTASK|Column|act_this_per_work_qty|double(22,6)|Actual this period labor units|
SUMTASK|Column|act_this_per_equip_cost|double(22,6)|Actual this period nonlabor cost|
SUMTASK|Column|act_this_per_equip_qty|double(22,6)|Actual this period nonlabor units|
SUMTASK|Column|act_this_per_mat_cost|double(22,6)|Actual this period material cost|
SUMTASK|Column|act_cost|double(22,6)|Actual cost|
SUMTASK|Column|act_equip_cost|double(22,6)|Actual nonlabor cost|
SUMTASK|Column|act_expense_cost|double(22,6)|Actual expense cost|
SUMTASK|Column|act_mat_cost|double(22,6)|Actual material cost|
SUMTASK|Column|act_work_cost|double(22,6)|Actual labor cost|
SUMTASK|Column|act_equip_qty|double(22,6)|Actual nonlabor units|
SUMTASK|Column|act_work_qty|double(22,6)|Actual labor units|
SUMTASK|Column|base_cost|double(22,6)|Baseline cost|
SUMTASK|Column|base_equip_cost|double(22,6)|Baseline nonlabor cost|
SUMTASK|Column|base_expense_cost|double(22,6)|Baseline expense cost|
SUMTASK|Column|base_mat_cost|double(22,6)|Baseline material cost|
SUMTASK|Column|base_work_cost|double(22,6)|Baseline labor cost|
SUMTASK|Column|base_equip_qty|double(22,6)|Baseline nonlabor units|
SUMTASK|Column|base_work_qty|double(22,6)|Baseline labor units|
SUMTASK|Column|remain_cost|double(22,6)|Remaining cost|
SUMTASK|Column|remain_equip_cost|double(22,6)|Remaining nonlabor cost|
SUMTASK|Column|remain_expense_cost|double(22,6)|Remaining expense cost|
SUMTASK|Column|remain_mat_cost|double(22,6)|Remaining material cost|
SUMTASK|Column|remain_work_cost|double(22,6)|Remaining labor cost|
SUMTASK|Column|remain_equip_qty|double(22,6)|Remaining nonlabor units|
SUMTASK|Column|remain_work_qty|double(22,6)|Remaining labor units|
SUMTASK|Column|target_cost|double(22,6)|Target Cost|
SUMTASK|Column|target_equip_cost|double(22,6)|Target NonLabor Cost|
SUMTASK|Column|target_expense_cost|double(22,6)|Target Expense Cost|
SUMTASK|Column|target_mat_cost|double(22,6)|Target Material Cost|
SUMTASK|Column|target_work_cost|double(22,6)|Target Work Cost|
SUMTASK|Column|target_equip_qty|double(22,6)|Tarket NonLabor Quantity|
SUMTASK|Column|target_work_qty|double(22,6)|Target Labor Quantity|
SUMTASK|Column|total_cost|double(22,6)|Total cost|
SUMTASK|Column|total_equip_cost|double(22,6)|Total nonlabor cost|
SUMTASK|Column|total_expense_cost|double(22,6)|Total expense cost|
SUMTASK|Column|total_mat_cost|double(22,6)|Total material cost|
SUMTASK|Column|total_work_cost|double(22,6)|Total labor cost|
SUMTASK|Column|total_equip_qty|double(22,6)|Total nonlabor units|
SUMTASK|Column|total_work_qty|double(22,6)|Total labor units|
SUMTASK|Column|target_start_date|date|Target start date|
SUMTASK|Column|target_end_date|date|Target end date|
SUMTASK|Column|target_drtn_hr_cnt|double(22,6)|Target duration|
SUMTASKSPREAD|Column|proj_id|integer|FK to PROJECT table - identifies the project|
SUMTASKSPREAD|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
SUMTASKSPREAD|Column|start_date|date|Start Date|
SUMTASKSPREAD|Column|end_date|date|End date|
SUMTASKSPREAD|Column|spread_type|string(20)|spread type|
SUMTASKSPREAD|Column|act_cost|double(22,6)|Actual cost|
SUMTASKSPREAD|Column|act_equip_cost|double(22,6)|Actual nonlabor cost|
SUMTASKSPREAD|Column|act_expense_cost|double(22,6)|Actual expense cost|
SUMTASKSPREAD|Column|act_mat_cost|double(22,6)|Actual material cost|
SUMTASKSPREAD|Column|act_work_cost|double(22,6)|Actual labor cost|
SUMTASKSPREAD|Column|act_equip_qty|double(22,6)|Actual nonlabor units|
SUMTASKSPREAD|Column|act_work_qty|double(22,6)|Actual labor units|
SUMTASKSPREAD|Column|base_cost|double(22,6)|Baseline cost|
SUMTASKSPREAD|Column|base_equip_cost|double(22,6)|Baseline nonlabor cost|
SUMTASKSPREAD|Column|base_expense_cost|double(22,6)|Baseline expense cost|
SUMTASKSPREAD|Column|base_mat_cost|double(22,6)|Baseline material cost|
SUMTASKSPREAD|Column|base_work_cost|double(22,6)|Baseline labor cost|
SUMTASKSPREAD|Column|base_equip_qty|double(22,6)|Baseline nonlabor units|
SUMTASKSPREAD|Column|base_work_qty|double(22,6)|Baseline labor units|
SUMTASKSPREAD|Column|late_remain_cost|double(22,6)|Late Remaining Cost|
SUMTASKSPREAD|Column|late_remain_equip_cost|double(22,6)|Late Remaining NonLabor Cost|
SUMTASKSPREAD|Column|late_remain_expense_cost|double(22,6)|Late Remaining Expense Cost|
SUMTASKSPREAD|Column|late_remain_mat_cost|double(22,6)|Late Remaining Material Cost|
SUMTASKSPREAD|Column|late_remain_work_cost|double(22,6)|Late Remaining Work Cost|
SUMTASKSPREAD|Column|late_remain_equip_qty|double(22,6)|Late Remaining NonLabor Quantity|
SUMTASKSPREAD|Column|late_remain_work_qty|double(22,6)|Late Remaining Labor Quantity|
SUMTASKSPREAD|Column|remain_cost|double(22,6)|Remaining cost|
SUMTASKSPREAD|Column|remain_equip_cost|double(22,6)|Remaining nonlabor cost|
SUMTASKSPREAD|Column|remain_expense_cost|double(22,6)|Remaining expense cost|
SUMTASKSPREAD|Column|remain_mat_cost|double(22,6)|Remaining material cost|
SUMTASKSPREAD|Column|remain_work_cost|double(22,6)|Remaining labor cost|
SUMTASKSPREAD|Column|remain_equip_qty|double(22,6)|Remaining nonlabor units|
SUMTASKSPREAD|Column|remain_work_qty|double(22,6)|Remaining labor units|
SUMTASKSPREAD|Column|target_cost|double(22,6)|Target Cost|
SUMTASKSPREAD|Column|target_equip_cost|double(22,6)|Target NonLabor Cost|
SUMTASKSPREAD|Column|target_expense_cost|double(22,6)|Target Expense Cost|
SUMTASKSPREAD|Column|target_mat_cost|double(22,6)|Target Material Cost|
SUMTASKSPREAD|Column|target_work_cost|double(22,6)|Target Work Cost|
SUMTASKSPREAD|Column|target_equip_qty|double(22,6)|Tarket NonLabor Quantity|
SUMTASKSPREAD|Column|target_work_qty|double(22,6)|Target Labor Quantity|
SUMTASKSPREAD|Column|total_cost|double(22,6)|Total cost|
SUMTASKSPREAD|Column|total_equip_cost|double(22,6)|Total nonlabor cost|
SUMTASKSPREAD|Column|total_expense_cost|double(22,6)|Total expense cost|
SUMTASKSPREAD|Column|total_mat_cost|double(22,6)|Total material cost|
SUMTASKSPREAD|Column|total_work_cost|double(22,6)|Total labor cost|
SUMTASKSPREAD|Column|total_equip_qty|double(22,6)|Total nonlabor units|
SUMTASKSPREAD|Column|total_work_qty|double(22,6)|Total labor units|
SUMTASKSPREAD|Column|bcwp|double(22,6)|Earned value (total) cost|
SUMTASKSPREAD|Column|bcws|double(22,6)|Planned value (total) cost|
SUMTASKSPREAD|Column|eac|double(22,6)|Estimate At Complete (total cost)|
SUMTASKSPREAD|Column|eac_work_qty|double(22,6)|Estimate At Complete labor units|
SUMTASKSPREAD|Column|etc|double(22,6)|Estimate To Complete (total cost)|
SUMTASKSPREAD|Column|etc_work_qty|double(22,6)|Estimate to complete labor units|
SUMTASKSPREAD|Column|perfm_work_qty|double(22,6)|Earned value labor units|
SUMTASKSPREAD|Column|sched_work_qty|double(22,6)|Planned value labor units|
SUMTASKSPREAD|Column|fin_period_act_work_qty|double(22,6)|Financial period actual labor units|
SUMTASKSPREAD|Column|fin_period_act_work_cost|double(22,6)|Financial period actual labor cost|
SUMTASKSPREAD|Column|fin_period_act_equip_qty|double(22,6)|Financial period actual NonLabor Units|
SUMTASKSPREAD|Column|fin_period_act_equip_cost|double(22,6)|Financial period actual NonLabor cost|
SUMTASKSPREAD|Column|fin_period_act_mat_cost|double(22,6)|Financial period actual material cost|
SUMTASKSPREAD|Column|fin_period_act_expense_cost|double(22,6)|Financial period actual expense cost|
SUMTASKSPREAD|Column|fin_period_total_work_qty|double(22,6)|Financial period total labor units|
SUMTASKSPREAD|Column|fin_period_total_work_cost|double(22,6)|Financial period total labor cost|
SUMTASKSPREAD|Column|fin_period_total_equip_qty|double(22,6)|Financial period total nonlabor units|
SUMTASKSPREAD|Column|fin_period_total_equip_cost|double(22,6)|Financial period total nonlabor cost|
SUMTASKSPREAD|Column|fin_period_total_mat_cost|double(22,6)|Financial period total material cost|
SUMTASKSPREAD|Column|fin_period_total_expense_cost|double(22,6)|Financial period total expense cost|
SUMTASKSPREAD|Column|fin_period_total_cost|double(22,6)|Financial period total cost|
SUMTASKSPREAD|Column|fin_period_act_cost|double(22,6)|Financial period actual cost|
SUMTASKSPREAD|Column|fin_period_bcwp|double(22,6)|Financial period earned value (total) cost|
SUMTASKSPREAD|Column|fin_period_perfm_work_qty|double(22,6)|Financial period earned value labor units|
SUMTASKSPREAD|Column|fin_period_eac|double(22,6)|Financial period estimate at complete (total cost)|
SUMTASKSPREAD|Column|fin_period_eac_work_qty|double(22,6)|Financial period estimate at completion labor units|
SUMTASKSPREAD|Column|fin_period_bcws|double(22,6)|Financial period planned value (total) cost|
SUMTASKSPREAD|Column|fin_period_sched_work_qty|double(22,6)|Financial period planned value labor units|
SUMTRSRC|Column|sumtrsrc_id|integer|Unique ID|
SUMTRSRC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
SUMTRSRC|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
SUMTRSRC|Column|start_date|date|starrt date|
SUMTRSRC|Column|end_date|date|end date|
SUMTRSRC|Column|spread_type|string(20)|spread type|
SUMTRSRC|Column|rsrc_id|integer|rsrc id|
SUMTRSRC|Column|role_id|integer|role id|
SUMTRSRC|Column|act_start_date|date|Actual start date|
SUMTRSRC|Column|act_end_date|date|actual end date|
SUMTRSRC|Column|remain_start_date|date|target start date|
SUMTRSRC|Column|remain_end_date|date|target end date|
SUMTRSRC|Column|overalloc_date|date|The first date for which the resource's allocation is above the resource's limit. Value is Null when resource is not overallocated within the time interval.|
SUMTRSRC|Column|staffed_act_qty|double(23,6)|Actual nonlabor units|
SUMTRSRC|Column|unstaffed_act_qty|double(23,6)|Actual nonlabor units|
SUMTRSRC|Column|staffed_act_cost|double(23,6)|Actual labor cost|
SUMTRSRC|Column|unstaffed_act_cost|double(23,6)|Actual labor cost|
SUMTRSRC|Column|staffed_act_ot_qty|double(23,6)|Actual overtime units|
SUMTRSRC|Column|unstaffed_act_ot_qty|double(23,6)|Actual overtime units|
SUMTRSRC|Column|staffed_act_ot_cost|double(23,6)|Actual overtime cost|
SUMTRSRC|Column|unstaffed_act_ot_cost|double(23,6)|Actual overtime cost|
SUMTRSRC|Column|staffed_act_reg_cost|double(23,6)|Actua reg cost|
SUMTRSRC|Column|unstaffed_act_reg_cost|double(23,6)|Actua reg cost|
SUMTRSRC|Column|staffed_act_reg_qty|double(23,6)|Actual reg units|
SUMTRSRC|Column|unstaffed_act_reg_qty|double(23,6)|Actual reg units|
SUMTRSRC|Column|staffed_late_remain_qty|double(23,6)|late remaiinig units|
SUMTRSRC|Column|unstaffed_late_remain_qty|double(23,6)|late remaiinig units|
SUMTRSRC|Column|staffed_late_remain_cost|double(23,6)|late remaining cost|
SUMTRSRC|Column|unstaffed_late_remain_cost|double(23,6)|late remaining cost|
SUMTRSRC|Column|staffed_remain_qty|double(23,6)|remaining units|
SUMTRSRC|Column|unstaffed_remain_qty|double(23,6)|remaining units|
SUMTRSRC|Column|staffed_remain_cost|double(23,6)|remaining cost|
SUMTRSRC|Column|unstaffed_remain_cost|double(23,6)|remaining cost|
SUMTRSRC|Column|staffed_target_qty|double(23,6)|target units|
SUMTRSRC|Column|unstaffed_target_qty|double(23,6)|target units|
SUMTRSRC|Column|staffed_target_cost|double(23,6)|target cost|
SUMTRSRC|Column|unstaffed_target_cost|double(23,6)|target cost|
SUMTRSRC|Column|staffed_total_qty|double(23,6)|total units|
SUMTRSRC|Column|unstaffed_total_qty|double(23,6)|total units|
SUMTRSRC|Column|staffed_total_cost|double(23,6)|total cost|
SUMTRSRC|Column|unstaffed_total_cost|double(23,6)|total cost|
SUMTRSRC|Column|fin_period_act_qty|double(23,6)|Financial period actual units|
SUMTRSRC|Column|fin_period_act_cost|double(23,6)|Financial period actual cost|
SUMTRSRC|Column|fin_period_total_qty|double(23,6)|Financial period total units|
SUMTRSRC|Column|fin_period_total_cost|double(23,6)|Financial period total cost|
TASK|Column|task_id|integer|FK to TASK table - identifies the task|
TASK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASK|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
TASK|Column|clndr_id|integer|FK to CALENDAR table - identifies the activity calendar|
TASK|Column|est_wt|double(22,2)|Estimation weight, for top-down estimation|
TASK|Column|phys_complete_pct|double(22,2)|Physical percent complete for the activity, entered by user. What percent of the physical work product has been completed|0
TASK|Column|rev_fdbk_flag|string(1)|Indicates whether activity has new feedback from primary resource|N'
TASK|Column|lock_plan_flag|string(1)|Indicates whether activity planned units locked, preventing overwrite by top-down estimation|N'
TASK|Column|auto_compute_act_flag|string(1)|Indicates whether to automatically compute actual units based on activity duration completed|N'
TASK|Column|complete_pct_type|string(10)|Controls how the activity percent complete is computed for the activity - either Duration (based on duration percent complete), Units (based on units percent complete), or Physical (entered by user)|CP_Drtn'
TASK|Column|task_type|string(10)|Activity type|
TASK|Column|duration_type|string(12)|Activity priority, used in multi-project resource leveling|
TASK|Column|review_type|string(12)|Indicates whether project manager must approve the completion of an activity marked proposed completed by primary resource|RV_OK'
TASK|Column|status_code|string(12)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
TASK|Column|task_code|string(40)|Activity code - unique within a project|
TASK|Column|task_name|string(120)|Activity name|
TASK|Column|rsrc_id|integer|FK to RSRC table - identifies the primary resource|
TASK|Column|total_float_hr_cnt|double(22,6)|Total float|
TASK|Column|free_float_hr_cnt|double(22,6)|Free float (hours)|
TASK|Column|remain_drtn_hr_cnt|double(22,6)|Remaining duration|
TASK|Column|act_work_qty|double(22,6)|Actual labor units|
TASK|Column|remain_work_qty|double(22,6)|Remaining labor units|
TASK|Column|target_work_qty|double(22,6)|Planned labor units (hours)|
TASK|Column|target_drtn_hr_cnt|double(22,6)|Planned duration (hours)|
TASK|Column|target_equip_qty|double(22,6)|Planned non-labor units (hours)|
TASK|Column|act_equip_qty|double(22,6)|Actual nonlabor units|
TASK|Column|remain_equip_qty|double(22,6)|Remaining nonlabor units|
TASK|Column|cstr_date|date|Activity constraint date|
TASK|Column|act_start_date|date|Actual start|
TASK|Column|act_end_date|date|Actual finish|
TASK|Column|late_start_date|date|Late start date|
TASK|Column|late_end_date|date|Late finish date|
TASK|Column|expect_end_date|date|Expected finish date, from primary resource|
TASK|Column|early_start_date|date|Early start date|
TASK|Column|early_end_date|date|Early finish date|
TASK|Column|restart_date|date|Remaining start|
TASK|Column|reend_date|date|Remaining finish|
TASK|Column|target_start_date|date|Planned start date|
TASK|Column|target_end_date|date|Planned finish date|
TASK|Column|review_end_date|date|Activity finish date while activity is proposed complete - when activity is marked completed the review finish date is copied to the actual finish date|
TASK|Column|rem_late_start_date|date|Remaining late start date|
TASK|Column|rem_late_end_date|date|Remaining late finish date|
TASK|Column|cstr_type|string(12)|Activity constraint type|
TASK|Column|priority_type|string(12)|Activity priority level|
TASK|Column|guid|string(22)|Global unique ID|
TASK|Column|tmpl_guid|string(22)|Methodology global unique ID|
TASK|Column|cstr_date2|date|Secondary constraint date|
TASK|Column|cstr_type2|string(12)|Secondary constraint type|
TASK|Column|float_path|integer|ID's the float path that each activity is on|
TASK|Column|float_path_order|integer|An ordering number for each activity on a float path|
TASK|Column|act_this_per_work_qty|double(22,6)|Actual this period labor units|
TASK|Column|act_this_per_equip_qty|double(22,6)|Actual this period nonlabor units|
TASK|Column|driving_path_flag|string(1)|Indicates if an activity is on the longest path|N'
TASK|Column|suspend_date|date|Date activity was suspended|
TASK|Column|resume_date|date|Date activity was resumed|
TASK|Column|external_early_start_date|date|Early start date for sharing schedules with Primavera Contractor|
TASK|Column|external_late_end_date|date|Late end date for sharing schedules with Primavera Contractor|
TASK|Column|location_id|integer|Activity Location|
TASK|Column|control_updates_flag|string(1)|Indicates whether the status updates must be approved before commiting changes|N'
TASK|Column|starred_flag|string(1)|Used by task owner to mark owned task|N'
TASK|Column|cbs_code|string(1024)|unique name of cbs code|
TASK|Column|cbs_id|integer|FK to CBS table - identifies the CBS|
TASK|Column|act_min_drtn|double(22,6)|Activity minimum duration|
TASK|Column|act_prob_drtn|double(22,6)|Activity most probable duration|
TASK|Column|act_max_drtn|double(22,6)|Activity maximum duration|
TASK|Column|pre_pess_start_date|date|Pre response Activity Pessimistic start - read only|
TASK|Column|pre_pess_finish_date|date|Pre response Activity Pessimistic finish - read only|
TASK|Column|post_pess_start_date|date|Post response Activity Pessimistic start - read only|
TASK|Column|post_pess_finish_date|date|Post response Activity Pessimistic finish - read only|
TASK|Column|task_status_ind|string(1)|Mapped to Lean task's Task Status indicator|
TASK|Column|task_status_dts|string(255)|Mapped to Lean Task's Task Status Dates|
TASK|Column|task_status_cmpl|string(255)|Mapped to Lean Task's Task Status Completion|
TASK|Column|scp_pct_complete|double(22,2)|Scope percent complete for the activity, entered by user|0
TASK|Column|wrk_pkg_id|string(60)|Work package id|
TASK|Column|wrk_pkg_name|string(255)|Work package name|
TASK|Column|pre_criticality_index|double(22,2)|Pre-Response Criticality- for Risk Integration with Primavera Cloud|
TASK|Column|post_criticality_index|double(22,2)|Post-Response Criticality- for Risk Integration with Primavera Cloud|
TASK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASK|Column|delete_date|date|Deleted date. Client maintained.|
TASKACTV|Column|task_id|integer|FK to TASK table - identifies the task|
TASKACTV|Column|actv_code_type_id|integer|FK to ACTVTYPE table - identifies the activity code type|
TASKACTV|Column|actv_code_id|integer|FK to ACTVCODE table - identifies the activity code value|
TASKACTV|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKACTV|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKACTV|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKACTV|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKACTV|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKACTV|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKACTV|Column|delete_date|date|Deleted date. Client maintained.|
TASKACTVX|Column|task_id|integer||
TASKACTVX|Column|actv_code_type_id|integer||
TASKACTVX|Column|activitycodedescription|string(255)||
TASKACTVX|Column|activitycodetypename|string(255)||
TASKACTVX|Column|activitycodetypescope|string(255)||
TASKACTVX|Column|activitycodevalue|string(255)||
TASKACTVX|Column|activityid|string(255)||
TASKACTVX|Column|activityname|string(255)||
TASKACTVX|Column|issecurecode|string(1)||
TASKACTVX|Column|create_date|date||sysdate
TASKACTVX|Column|update_date|date||sysdate
TASKCBSX|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKCBSX|Column|cbs_id|integer|FK to CBS table - identifies the CBS|
TASKCBSX|Column|target_start_date|date|Summarized planned start date|
TASKCBSX|Column|target_end_date|date|Summarized planned finish date|
TASKCBSX|Column|act_start_date|date|Summarized Actual start date|
TASKCBSX|Column|act_end_date|date|Summarized actual finish date|
TASKCBSX|Column|remain_start_date|date|Summarized remaining early start date|
TASKCBSX|Column|remain_end_date|date|Summarized remaining early finish date|
TASKCBSX|Column|total_drtn_hr_cnt|double(22,6)|Summarized Planned Duration|
TASKCBSX|Column|remain_drtn_hr_cnt|double(22,6)|Summarized Remaining duration|
TASKCBSX|Column|act_drtn_hr_cnt|double(22,6)|Summarized Actual duration|
TASKCBSX|Column|total_percent_complete|double(22,2)|Summarized percent complete|
TASKDOC|Column|taskdoc_id|integer|Unique ID|
TASKDOC|Column|doc_id|integer|FK to DOCUMENT table - identifies the document|
TASKDOC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKDOC|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
TASKDOC|Column|wp_flag|string(1)|Identifies which documents are work products (outputs) for the activity|N'
TASKDOC|Column|task_id|integer|FK to TASK table - identifies the task|
TASKDOC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKDOC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKDOC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKDOC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKDOC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKDOC|Column|delete_date|date|Deleted date. Client maintained.|
TASKDOCX|Column|taskdoc_id|integer||
TASKDOCX|Column|activityid|string(255)||
TASKDOCX|Column|activityname|string(255)||
TASKDOCX|Column|documenttitle|string(255)||
TASKDOCX|Column|projectid|string(255)||
TASKDOCX|Column|wbscode|string(255)||
TASKDOCX|Column|wbsname|string(255)||
TASKDOCX|Column|create_date|date||sysdate
TASKDOCX|Column|update_date|date||sysdate
TASKFDBK|Column|task_id|integer|FK to TASK table - identifies the task|
TASKFDBK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKFDBK|Column|task_fdbk|blob|Activity feedback stored as text string|
TASKFDBK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKFDBK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKFDBK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKFDBK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKFDBK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKFDBK|Column|delete_date|date|Deleted date. Client maintained.|
TASKFIN|Column|fin_dates_id|integer|FK to FINDATEStable - identifies the financial period|
TASKFIN|Column|task_id|integer|FK to TASK table - identifies the activity|
TASKFIN|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKFIN|Column|act_work_qty|double(22,6)|Actual Labor Quantity|
TASKFIN|Column|act_work_cost|double(22,6)|Actual Labor Cost|
TASKFIN|Column|act_equip_qty|double(22,6)|Actual non-labor Quantity|
TASKFIN|Column|act_equip_cost|double(22,6)|Actual non-labor Cost|
TASKFIN|Column|act_mat_cost|double(22,6)|Actual Material Cost|
TASKFIN|Column|act_expense_cost|double(22,6)|Actual Expense Cost|
TASKFIN|Column|bcwp|double(22,6)|Period earned value cost|
TASKFIN|Column|sched_work_qty|double(22,6)|Period planned value labor units|
TASKFIN|Column|bcws|double(22,6)|Period planned value cost|
TASKFIN|Column|perfm_work_qty|double(22,6)|Period earned value labor units|
TASKFIN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKFIN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKFIN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKFIN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKFIN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKFIN|Column|delete_date|date|Deleted date. Client maintained.|
TASKFINX|Column|fin_dates_id|integer||
TASKFINX|Column|task_id|integer||
TASKFINX|Column|wbsobjectid|integer||
TASKFINX|Column|create_date|date||sysdate
TASKFINX|Column|update_date|date||sysdate
TASKMEMO|Column|memo_id|integer|Unique ID|
TASKMEMO|Column|task_id|integer|FK to TASK table - identifies the task|
TASKMEMO|Column|memo_type_id|integer|FK to MEMOTYPE table - identifies the notebook topic|
TASKMEMO|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKMEMO|Column|task_memo|blob|Specification contents stored as text string|
TASKMEMO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKMEMO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKMEMO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKMEMO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKMEMO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKMEMO|Column|delete_date|date|Deleted date. Client maintained.|
TASKMEMOX|Column|memo_id|integer||
TASKMEMOX|Column|activityid|string(255)||
TASKMEMOX|Column|activityname|string(255)||
TASKMEMOX|Column|notebooktopicname|string(255)||
TASKMEMOX|Column|projectid|string(255)||
TASKMEMOX|Column|rawtextnote|clob||
TASKMEMOX|Column|wbsobjectid|integer||
TASKMEMOX|Column|create_date|date||sysdate
TASKMEMOX|Column|update_date|date||sysdate
TASKNOTE|Column|task_id|integer|FK to TASK table - identifies the task|
TASKNOTE|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKNOTE|Column|task_notes|blob|Activity notes stored as text string|
TASKNOTE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKNOTE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKNOTE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKNOTE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKNOTE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKNOTE|Column|delete_date|date|Deleted date. Client maintained.|
TASKPRED|Column|task_pred_id|integer|Unique ID|
TASKPRED|Column|task_id|integer|FK to TASK table - identifies the task|
TASKPRED|Column|pred_task_id|integer|FK to TASK table - identifies the predecessor activity|
TASKPRED|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKPRED|Column|pred_proj_id|integer|FK to PROJECT table - identifies the predecessor project|
TASKPRED|Column|pred_type|string(12)|Dependency type - FS/FF/SS/SF|
TASKPRED|Column|lag_hr_cnt|double(22,6)|Time lag of dependency|
TASKPRED|Column|comments|string(250)|Field to save comments on the Relationship|
TASKPRED|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKPRED|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKPRED|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKPRED|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKPRED|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKPRED|Column|delete_date|date|Deleted date. Client maintained.|
TASKPREDX|Column|task_pred_id|integer||
TASKPREDX|Column|predecessoractivityid|string(255)||
TASKPREDX|Column|predecessoractivityname|string(255)||
TASKPREDX|Column|predecessorprojectid|string(255)||
TASKPREDX|Column|successoractivityid|string(255)||
TASKPREDX|Column|successoractivityname|string(255)||
TASKPREDX|Column|successorprojectid|string(255)||
TASKPREDX|Column|driving|string(1)||
TASKPREDX|Column|create_date|date||sysdate
TASKPREDX|Column|update_date|date||sysdate
TASKPROC|Column|proc_id|integer|Unique ID|
TASKPROC|Column|task_id|integer|FK to TASK table - identifies the task|
TASKPROC|Column|seq_num|integer|Sequence number for sorting|
TASKPROC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKPROC|Column|complete_flag|string(1)|Indicates step has been completed|N'
TASKPROC|Column|proc_name|string(120)|Step name|
TASKPROC|Column|proc_wt|double(22,2)|Relative weight or contribution of work on task Step Weight|
TASKPROC|Column|complete_pct|double(22,2)|Pct complete for the step, entered by the user|
TASKPROC|Column|proc_descr|blob|Step description stored as text string|
TASKPROC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKPROC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKPROC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKPROC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKPROC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKPROC|Column|delete_date|date|Deleted date. Client maintained.|
TASKPROCX|Column|proc_id|integer||
TASKPROCX|Column|activityid|string(255)||
TASKPROCX|Column|activityname|string(255)||
TASKPROCX|Column|projectid|string(255)||
TASKPROCX|Column|wbsobjectid|integer||
TASKPROCX|Column|weightpercent|number||
TASKPROCX|Column|create_date|date||sysdate
TASKPROCX|Column|update_date|date||sysdate
TASKRISK|Column|task_id|integer|FK to TASK table - identifies the activity|
TASKRISK|Column|risk_id|integer|FK to RISK table - identifies the risk|
TASKRISK|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKRISK|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKRISK|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKRISK|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKRISK|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKRISK|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKRISK|Column|delete_date|date|Deleted date. Client maintained.|
TASKRISKX|Column|task_id|integer||
TASKRISKX|Column|risk_id|integer||
TASKRISKX|Column|projectid|string(40)||
TASKRISKX|Column|projectname|string(100)||
TASKRISKX|Column|activityid|string(40)||
TASKRISKX|Column|activityname|string(125)||
TASKRISKX|Column|riskname|string(200)||
TASKRISKX|Column|create_date|date||sysdate
TASKRISKX|Column|update_date|date||sysdate
TASKRSRC|Column|taskrsrc_id|integer|Unique ID|
TASKRSRC|Column|task_id|integer|FK to TASK table - identifies the task|
TASKRSRC|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKRSRC|Column|rsrc_type|string(10)|Resource type Labor, Equipment, or Material|RT_Labor'
TASKRSRC|Column|cost_qty_link_flag|string(1)|Indicates whether costs and quantities are linked for this resource assignment|N'
TASKRSRC|Column|role_id|integer|FK to ROLES table - identifies the role|
TASKRSRC|Column|acct_id|integer|FK to ACCOUNT table - identifies cost account for activity|
TASKRSRC|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
TASKRSRC|Column|pobs_id|integer|FK to POBS table|
TASKRSRC|Column|skill_level|integer|Proficiency level|
TASKRSRC|Column|pend_complete_pct|double(22,2)|Pending percent complete, entered by primary resource|
TASKRSRC|Column|remain_qty|double(22,6)|Count of units for remaining work (hours)|
TASKRSRC|Column|pend_remain_qty|double(22,6)|Pending count of units for remaining work (hours)|
TASKRSRC|Column|target_qty|double(22,6)|Planned units (hours)|
TASKRSRC|Column|remain_qty_per_hr|double(22,8)|Units per time for remaining work (hours per hour)|
TASKRSRC|Column|pend_act_reg_qty|double(22,6)|Pending actual regular units, entered by primary resource (hours)|
TASKRSRC|Column|target_lag_drtn_hr_cnt|double(22,6)|Time lag of activity-resource start date wrt activity start date (hours)|
TASKRSRC|Column|target_qty_per_hr|double(22,8)|Planned units per time (hours per hour)|
TASKRSRC|Column|act_ot_qty|double(22,6)|Actual overtime units (hours)|
TASKRSRC|Column|pend_act_ot_qty|double(22,6)|Pending actual overtime units, entered by primary resource (hours)|
TASKRSRC|Column|act_reg_qty|double(22,6)|Actual regular units (hours)|
TASKRSRC|Column|relag_drtn_hr_cnt|double(22,6)|Time lag of remaining work wrt activity start date|
TASKRSRC|Column|ot_factor|double(22,3)|Multiplier factor to compute overtime price from regular price|
TASKRSRC|Column|cost_per_qty|double(22,8)|Price per time|
TASKRSRC|Column|target_cost|double(22,6)|Planned cost|
TASKRSRC|Column|act_reg_cost|double(22,6)|Actual regular cost|
TASKRSRC|Column|act_ot_cost|double(22,6)|Actual overtime cost|
TASKRSRC|Column|remain_cost|double(22,6)|Remaining cost|
TASKRSRC|Column|act_start_date|date|Actual start|
TASKRSRC|Column|act_end_date|date|Actual finish|
TASKRSRC|Column|restart_date|date|Remaining start|
TASKRSRC|Column|reend_date|date|Remaining finish|
TASKRSRC|Column|target_start_date|date|Planned start date|
TASKRSRC|Column|target_end_date|date|Planned finish date|
TASKRSRC|Column|rem_late_start_date|date|Remaining late start date|
TASKRSRC|Column|rem_late_end_date|date|Remaining late finish date|
TASKRSRC|Column|guid|string(22)|Global unique ID|
TASKRSRC|Column|rate_type|string(14)|Multiple resource rates|COST_PER_QTY'
TASKRSRC|Column|act_this_per_cost|double(22,6)|Actual this period cost (will be labor or non labor)|
TASKRSRC|Column|act_this_per_qty|double(22,6)|Actual this period units (hours) (will be labor or non labor)|
TASKRSRC|Column|curv_id|integer|FK to RSRCCURV table - identifies curve for assignments|
TASKRSRC|Column|rollup_dates_flag|string(1)|Indicates if the rsource dates should be rolled up to the activity when the resource dates are racalculated or updated. Default is def_rollup_flag in PROJECT|Y'
TASKRSRC|Column|cost_per_qty_source_type|string(24)|Indicates whether the price/unit used is from the resource or role when both are assigned.|ST_Rsrc'
TASKRSRC|Column|remain_crv|string(4000)|Stores profile(Manual Curve) for remaining|
TASKRSRC|Column|target_crv|string(4000)|Stores profile(Manual Curve) for planned|
TASKRSRC|Column|actual_crv|string(4000)|Stores profile(Manual Curve) for actual|
TASKRSRC|Column|rsrc_request_data|blob|Resource request criteria (in addition to the primary role)|
TASKRSRC|Column|ts_pend_act_end_flag|string(1)|Timesheet flag to enable resuorce to mark an assignment as complete|N'
TASKRSRC|Column|prior_ts_act_reg_qty|double(22,6)|Stores last period actual regular units for JDE|
TASKRSRC|Column|prior_ts_act_ot_qty|double(22,6)|Stores last period actual overtime units for JDE|
TASKRSRC|Column|starred_flag|string(1)|Used by task assignee to mark assigned task|N'
TASKRSRC|Column|cbs_id|integer|Unique ID|
TASKRSRC|Column|prev_cost_per_qty|string(22)|To store Price per Time|
TASKRSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKRSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKRSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKRSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKRSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKRSRC|Column|delete_date|date|Deleted date. Client maintained.|
TASKRSRCX|Column|taskrsrc_id|integer||
TASKRSRCX|Column|proficiency|string(24)||
TASKRSRCX|Column|remaininglag|number||
TASKRSRCX|Column|activityid|string(255)||
TASKRSRCX|Column|activityname|string(255)||
TASKRSRCX|Column|actualcost|number||
TASKRSRCX|Column|actualduration|number||
TASKRSRCX|Column|actualunits|number||
TASKRSRCX|Column|atcompletioncost|number||
TASKRSRCX|Column|atcompletionduration|number||
TASKRSRCX|Column|atcompletionunits|number||
TASKRSRCX|Column|autocomputeactuals|string(1)||
TASKRSRCX|Column|calendarname|string(255)||
TASKRSRCX|Column|calendarobjectid|integer||
TASKRSRCX|Column|costaccountid|string(255)||
TASKRSRCX|Column|costaccountname|string(255)||
TASKRSRCX|Column|finishdate|date||
TASKRSRCX|Column|isactive|string(1)||
TASKRSRCX|Column|isovertimeallowed|string(1)||
TASKRSRCX|Column|isprimaryresource|string(1)||
TASKRSRCX|Column|plannedduration|number||
TASKRSRCX|Column|priceperunit|number||
TASKRSRCX|Column|projectid|string(255)||
TASKRSRCX|Column|remainingduration|number||
TASKRSRCX|Column|resourcecalendarname|string(255)||
TASKRSRCX|Column|resourcecurvename|string(255)||
TASKRSRCX|Column|resourceid|string(255)||
TASKRSRCX|Column|resourcename|string(255)||
TASKRSRCX|Column|roleid|string(255)||
TASKRSRCX|Column|rolename|string(255)||
TASKRSRCX|Column|staffedremainingcost|number||
TASKRSRCX|Column|staffedremainingunits|number||
TASKRSRCX|Column|startdate|date||
TASKRSRCX|Column|unitspercentcomplete|number||
TASKRSRCX|Column|unstaffedremainingcost|number||
TASKRSRCX|Column|unstaffedremainingunits|number||
TASKRSRCX|Column|wbsobjectid|integer||
TASKRSRCX|Column|create_date|date||sysdate
TASKRSRCX|Column|update_date|date||sysdate
TASKSUM|Column|task_sum_id|integer|Unique ID|
TASKSUM|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
TASKSUM|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKSUM|Column|complete_cnt|integer|Actual completed activities|
TASKSUM|Column|active_cnt|integer|Actual in-progress activities|
TASKSUM|Column|notstarted_cnt|integer|Actual not-started activities|
TASKSUM|Column|base_complete_cnt|integer|Baseline completed activities|
TASKSUM|Column|base_active_cnt|integer|Baseline in-progress activities|
TASKSUM|Column|base_notstarted_cnt|integer|Baseline not-started activities|
TASKSUM|Column|act_drtn_hr_cnt|double(22,6)|Actual duration|
TASKSUM|Column|act_equip_qty|double(22,6)|Actual nonlabor units|
TASKSUM|Column|act_work_qty|double(22,6)|Actual labor units|
TASKSUM|Column|total_drtn_hr_cnt|double(22,6)|At completion duration|
TASKSUM|Column|base_drtn_hr_cnt|double(22,6)|Baseline duration|
TASKSUM|Column|base_work_qty|double(22,6)|Baseline labor units|
TASKSUM|Column|base_equip_qty|double(22,6)|Baseline nonlabor units|
TASKSUM|Column|etc_work_qty|double(22,6)|Estimate to complete labor units|
TASKSUM|Column|remain_drtn_hr_cnt|double(22,6)|Remaining duration|
TASKSUM|Column|remain_work_qty|double(22,6)|Remaining labor units|
TASKSUM|Column|remain_equip_qty|double(22,6)|Remaining nonlabor units|
TASKSUM|Column|total_float_hr_cnt|double(22,6)|Total float|
TASKSUM|Column|act_expense_cost|double(22,6)|Actual expense cost|
TASKSUM|Column|act_work_cost|double(22,6)|Actual labor cost|
TASKSUM|Column|act_equip_cost|double(22,6)|Actual nonlabor cost|
TASKSUM|Column|base_expense_cost|double(22,6)|Baseline expense cost|
TASKSUM|Column|base_work_cost|double(22,6)|Baseline labor cost|
TASKSUM|Column|base_equip_cost|double(22,6)|Baseline nonlabor cost|
TASKSUM|Column|bcwp|double(22,6)|Earned value (total) cost|
TASKSUM|Column|etc|double(22,6)|Estimate To Complete (total cost)|
TASKSUM|Column|bcws|double(22,6)|Planned value (total) cost|
TASKSUM|Column|remain_expense_cost|double(22,6)|Remaining expense cost|
TASKSUM|Column|remain_work_cost|double(22,6)|Remaining labor cost|
TASKSUM|Column|remain_equip_cost|double(22,6)|Remaining nonlabor cost|
TASKSUM|Column|perfm_work_qty|double(22,6)|Earned value labor units|
TASKSUM|Column|sched_work_qty|double(22,6)|Planned value labor units|
TASKSUM|Column|act_end_date|date|Actual finish|
TASKSUM|Column|act_start_date|date|Actual start|
TASKSUM|Column|base_end_date|date|Baseline finish|
TASKSUM|Column|base_start_date|date|Baseline start|
TASKSUM|Column|reend_date|date|Remaining finish|
TASKSUM|Column|restart_date|date|Remaining start|
TASKSUM|Column|act_this_per_work_cost|double(22,6)|Actual this period labor cost|
TASKSUM|Column|act_this_per_work_qty|double(22,6)|Actual this period labor units|
TASKSUM|Column|act_this_per_equip_cost|double(22,6)|Actual this period nonlabor cost|
TASKSUM|Column|act_this_per_equip_qty|double(22,6)|Actual this period nonlabor units|
TASKSUM|Column|base_mat_cost|double(22,6)|Baseline material cost|
TASKSUM|Column|remain_mat_cost|double(22,6)|Remaining material cost|
TASKSUM|Column|act_mat_cost|double(22,6)|Actual material cost|
TASKSUM|Column|act_this_per_mat_cost|double(22,6)|Actual this period material cost|
TASKSUM|Column|spread_data|blob|Contains the spread data (time bins of cost and units) stored in a memo field|
TASKSUM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKSUM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKSUM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKSUM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKSUM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKSUM|Column|delete_date|date|Deleted date. Client maintained.|
TASKSUMFIN|Column|task_sum_fin_id|integer|Unique ID|
TASKSUMFIN|Column|fin_dates_id|integer|FK to FINDATES table - identifies the financial period id|
TASKSUMFIN|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
TASKSUMFIN|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKSUMFIN|Column|task_sum_id|integer|FK to TASKSUM table - identifies the task summary id|
TASKSUMFIN|Column|act_work_qty|double(22,6)|Actual labor units|
TASKSUMFIN|Column|act_work_cost|double(22,6)|Actual labor cost|
TASKSUMFIN|Column|act_equip_qty|double(22,6)|Actual nonlabor units|
TASKSUMFIN|Column|act_equip_cost|double(22,6)|Actual nonlabor cost|
TASKSUMFIN|Column|act_mat_cost|double(22,6)|Actual material cost|
TASKSUMFIN|Column|act_expense_cost|double(22,6)|Actual expense cost|
TASKSUMFIN|Column|total_work_qty|double(22,6)|Total labor units|
TASKSUMFIN|Column|total_work_cost|double(22,6)|Total labor cost|
TASKSUMFIN|Column|total_equip_qty|double(22,6)|Total nonlabor units|
TASKSUMFIN|Column|total_equip_cost|double(22,6)|Total nonlabor cost|
TASKSUMFIN|Column|total_mat_cost|double(22,6)|Total material cost|
TASKSUMFIN|Column|total_expense_cost|double(22,6)|Total expense cost|
TASKSUMFIN|Column|total_cost|double(22,6)|Total cost|
TASKSUMFIN|Column|act_cost|double(22,6)|Actual cost|
TASKSUMFIN|Column|bcwp|double(22,6)|Earned value (total) cost|
TASKSUMFIN|Column|perfm_work_qty|double(22,6)|Earned value labor units|
TASKSUMFIN|Column|etc|double(22,6)|Estimate to Completion (total cost)|
TASKSUMFIN|Column|etc_work_qty|double(22,6)|Estimate to Completion labor units|
TASKSUMFIN|Column|eac|double(22,6)|Estimate at Completion (total cost)|
TASKSUMFIN|Column|eac_work|double(22,6)|Estimate at Completion labor units|
TASKSUMFIN|Column|bcws|double(22,6)|Planned value (total) cost|
TASKSUMFIN|Column|acwp|double(22,6)|Actual Cost - Earned Value Field|
TASKSUMFIN|Column|sched_work_qty|double(22,6)|Planned value labor units|
TASKSUMFIN|Column|base_cost|double(22,6)|Baseline cost|
TASKSUMFIN|Column|base_work_qty|double(22,6)|Baseline labor units|
TASKSUMFIN|Column|base_work_cost|double(22,6)|Baseline labor cost|
TASKSUMFIN|Column|base_mat_cost|double(22,6)|Baseline material cost|
TASKSUMFIN|Column|base_equip_cost|double(22,6)|Baseline nonlabor cost|
TASKSUMFIN|Column|base_equip_qty|double(22,6)|Baseline nonlabor units|
TASKSUMFIN|Column|base_expense_cost|double(22,6)|Baseline expense cost|
TASKSUMFIN|Column|remain_cost|double(22,6)|Remaining cost|
TASKSUMFIN|Column|remain_work_qty|double(22,6)|Remaining labor units|
TASKSUMFIN|Column|remain_work_cost|double(22,6)|Remaining labor cost|
TASKSUMFIN|Column|remain_mat_cost|double(22,6)|Remaining material cost|
TASKSUMFIN|Column|remain_equip_cost|double(22,6)|Remaining nonlabor cost|
TASKSUMFIN|Column|remain_equip_qty|double(22,6)|Remaining nonlabor units|
TASKSUMFIN|Column|remain_expense_cost|double(22,6)|Remaining expense cost|
TASKSUMFIN|Column|target_cost|double(22,6)|Target cost|
TASKSUMFIN|Column|target_equip_cost|double(22,6)|Target nonlabor cost|
TASKSUMFIN|Column|target_equip_qty|double(22,6)|Target nonlabor units|
TASKSUMFIN|Column|target_expense_cost|double(22,6)|Target expense cost|
TASKSUMFIN|Column|target_mat_cost|double(22,6)|Target material cost|
TASKSUMFIN|Column|target_work_cost|double(22,6)|Target labor cost|
TASKSUMFIN|Column|target_work_qty|double(22,6)|Target labor units|
TASKSUMFIN|Column|late_remain_work_qty|double(22,6)|Late Remaining labor units|
TASKSUMFIN|Column|late_remain_work_cost|double(22,6)|Late Remaining labor cost|
TASKSUMFIN|Column|late_remain_equip_cost|double(22,6)|Late Remaining nonlabor cost|
TASKSUMFIN|Column|late_remain_equip_qty|double(22,6)|Late Remaining nonlabor units|
TASKSUMFIN|Column|late_remain_cost|double(22,6)|Late Remaining cost|
TASKSUMFIN|Column|late_remain_mat_cost|double(22,6)|Late Remaining material cost|
TASKSUMFIN|Column|late_remain_expense_cost|double(22,6)|Late Remaining expense cost|
TASKSUMFIN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKSUMFIN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKSUMFIN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKSUMFIN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKSUMFIN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKSUMFIN|Column|delete_date|date|Deleted date. Client maintained.|
TASKUSER|Column|task_id|integer|PK and FK to TASK TABLE|
TASKUSER|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
TASKUSER|Column|proj_id|integer|FK to project|
TASKUSER|Column|starred_flag|string(1)|Used by task owner to mark owned task|N'
TASKUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKUSER|Column|delete_date|date|Deleted date. Client maintained.|
TASKWKSP|Column|workspace_id|integer|FK to WORKSPACE table - identifies the workspace|
TASKWKSP|Column|task_id|integer|FK to TASK table - identifies the task|
TASKWKSP|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TASKWKSP|Column|cr_external_key|string(4000)|Content repository unique key|
TASKWKSP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TASKWKSP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TASKWKSP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TASKWKSP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TASKWKSP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TASKWKSP|Column|delete_date|date|Deleted date. Client maintained.|
TASKX|Column|accountingvariance|number||
TASKX|Column|accountingvariancelaborunits|number||
TASKX|Column|actualduration|number||
TASKX|Column|actualexpensecost|number||
TASKX|Column|actuallaborcost|number||
TASKX|Column|actualmaterialcost|number||
TASKX|Column|actualnonlaborcost|number||
TASKX|Column|actualthisperiodlaborcost|number||
TASKX|Column|actualthisperiodmaterialcost|number||
TASKX|Column|actualthisperiodnonlaborcost|number||
TASKX|Column|actualtotalcost|number||
TASKX|Column|actualtotalunits|number||
TASKX|Column|atcompletionduration|number||
TASKX|Column|atcompletionexpensecost|number||
TASKX|Column|atcompletionlaborcost|number||
TASKX|Column|atcompletionlaborunits|number||
TASKX|Column|atcompletionlaborunitsvariance|number||
TASKX|Column|atcompletionmaterialcost|number||
TASKX|Column|atcompletionnonlaborcost|number||
TASKX|Column|atcompletionnonlaborunits|number||
TASKX|Column|atcompletiontotalcost|number||
TASKX|Column|atcompletiontotalunits|number||
TASKX|Column|atcompletionvariance|number||
TASKX|Column|baselineduration|number||
TASKX|Column|baselinefinishdate|date||
TASKX|Column|baselineplannedduration|number||
TASKX|Column|baselineplannedexpensecost|number||
TASKX|Column|baselineplannedlaborcost|number||
TASKX|Column|baselineplannedlaborunits|number||
TASKX|Column|baselineplannedmaterialcost|number||
TASKX|Column|baselineplannednonlaborcost|number||
TASKX|Column|baselineplannednonlaborunits|number||
TASKX|Column|baselineplannedtotalcost|number||
TASKX|Column|baselinestartdate|date||
TASKX|Column|baselinelatestartdate|date||
TASKX|Column|baseline1latestartdate|date||
TASKX|Column|baselinelatefinishdate|date||
TASKX|Column|baseline1latefinishdate|date||
TASKX|Column|budgetatcompletion|number||
TASKX|Column|calendarname|string(255)||
TASKX|Column|costpercentcomplete|number||
TASKX|Column|costpercentofplanned|number||
TASKX|Column|costperformanceindex|number||
TASKX|Column|costperformanceindexlaborunits|number||
TASKX|Column|costvariance|number||
TASKX|Column|costvarianceindex|number||
TASKX|Column|costvarianceindexlaborunits|number||
TASKX|Column|costvariancelaborunits|number||
TASKX|Column|datadate|date||
TASKX|Column|duration1variance|number||
TASKX|Column|durationpercentcomplete|number||
TASKX|Column|durationpercentofplanned|number||
TASKX|Column|durationvariance|number||
TASKX|Column|earnedvaluecost|number||
TASKX|Column|earnedvaluelaborunits|number||
TASKX|Column|estimateatcompletioncost|number||
TASKX|Column|estimateatcompletionlaborunits|number||
TASKX|Column|estimatetocomplete|number||
TASKX|Column|estimatetocompletelaborunits|number||
TASKX|Column|expensecost1variance|number||
TASKX|Column|expensecostpercentcomplete|number||
TASKX|Column|expensecostvariance|number||
TASKX|Column|finishdate|date||
TASKX|Column|finishdate1variance|number||
TASKX|Column|finishdatevariance|number||
TASKX|Column|iscritical|string(1)||
TASKX|Column|laborcost1variance|number||
TASKX|Column|laborcostpercentcomplete|number||
TASKX|Column|laborcostvariance|number||
TASKX|Column|laborunits1variance|number||
TASKX|Column|laborunitspercentcomplete|number||
TASKX|Column|laborunitsvariance|number||
TASKX|Column|materialcost1variance|number||
TASKX|Column|materialcostpercentcomplete|number||
TASKX|Column|materialcostvariance|number||
TASKX|Column|nonlaborcost1variance|number||
TASKX|Column|nonlaborcostpercentcomplete|number||
TASKX|Column|nonlaborcostvariance|number||
TASKX|Column|nonlaborunits1variance|number||
TASKX|Column|nonlaborunitspercentcomplete|number||
TASKX|Column|nonlaborunitsvariance|number||
TASKX|Column|percentcomplete|number||
TASKX|Column|performancepercentcomplete|number||
TASKX|Column|physicalpercentcomplete|number||
TASKX|Column|plannedexpensecost|number||
TASKX|Column|plannedlaborcost|number||
TASKX|Column|plannedmaterialcost|number||
TASKX|Column|plannednonlaborcost|number||
TASKX|Column|plannedtotalcost|number||
TASKX|Column|plannedtotalunits|number||
TASKX|Column|plannedvaluecost|number||
TASKX|Column|plannedvaluelaborunits|number||
TASKX|Column|primaryresourceid|string(255)||
TASKX|Column|primaryresourcename|string(255)||
TASKX|Column|remainingexpensecost|number||
TASKX|Column|remainingfloat|number||
TASKX|Column|remaininglaborcost|number||
TASKX|Column|remainingmaterialcost|number||
TASKX|Column|remainingnonlaborcost|number||
TASKX|Column|remainingtotalcost|number||
TASKX|Column|remainingtotalunits|number||
TASKX|Column|schedulepercentcomplete|number||
TASKX|Column|scheduleperfindexlaborunits|number||
TASKX|Column|scheduleperformanceindex|number||
TASKX|Column|schedulevariance|number||
TASKX|Column|schedulevarianceindex|number||
TASKX|Column|schedulevariancelaborunits|number||
TASKX|Column|schedulevarindexlaborunits|number||
TASKX|Column|startdate|date||
TASKX|Column|startdate1variance|number||
TASKX|Column|startdatevariance|number||
TASKX|Column|tocompleteperformanceindex|number||
TASKX|Column|totalcost1variance|number||
TASKX|Column|totalcostvariance|number||
TASKX|Column|unitspercentcomplete|number||
TASKX|Column|wbscode|string(255)||
TASKX|Column|wbsname|string(255)||
TASKX|Column|activityownerobjectid|integer||
TASKX|Column|activityowner|string(255)||
TASKX|Column|actualprogressdate|date||
TASKX|Column|locationname|string(255)|Name for this location|
TASKX|Column|cbscode|string(120)|unique name for cbs code|
TASKX|Column|create_date|date||sysdate
TASKX|Column|update_date|date||sysdate
THRSPARM|Column|thresh_parm_id|integer|Unique ID|
THRSPARM|Column|seq_num|integer|Sequence number for sorting|
THRSPARM|Column|wbs_flag|string(1)|Indicates whether to monitor WBSs|N'
THRSPARM|Column|task_flag|string(1)|Indicates whether to monitor activities|N'
THRSPARM|Column|rsrc_flag|string(1)|Indicates whether to monitor resources|N'
THRSPARM|Column|thresh_parm_type|string(12)|Threshold parameter type - duration / money / percent / ratio|
THRSPARM|Column|thresh_parm_name|string(80)|Threshold parameter name|
THRSPARM|Column|thresh_field_name|string(40)|Threshold parameter internal field name - mapped to virtual table|
THRSPARM|Column|thresh_short_name|string(80)|Abbreviation for threshold parameter|
THRSPARM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
THRSPARM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
THRSPARM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
THRSPARM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
THRSPARM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
THRSPARM|Column|delete_date|date|Deleted date. Client maintained.|
TIMESHT|Column|ts_id|integer|Unique ID|
TIMESHT|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
TIMESHT|Column|daily_flag|string(1)|Indicates whether timesheet hours entered daily or for entire timesheet reporting period|Y'
TIMESHT|Column|status_code|string(20)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
TIMESHT|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
TIMESHT|Column|last_recv_date|date|Last date the timesheet was submitted by the user (Remote or Direct ERPS)|
TIMESHT|Column|status_date|date|Date of the last change to the status of the timesheet|
TIMESHT|Column|ts_notes|blob|Timesheet notes entered by resource and/or timesheet reviewer|
TIMESHT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TIMESHT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TIMESHT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TIMESHT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TIMESHT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TIMESHT|Column|delete_date|date|Deleted date. Client maintained.|
TIMESHTX|Column|ts_id|integer||
TIMESHTX|Column|rsrc_id|integer||
TIMESHTX|Column|resourceid|string(255)||
TIMESHTX|Column|resourcename|string(255)||
TIMESHTX|Column|create_date|date||sysdate
TIMESHTX|Column|update_date|date||sysdate
TMPLCATG|Column|tmplcatg_catg_id|integer|Unique ID|
TMPLCATG|Column|catg_name|string(255)|Name of the template category|
TMPLCATG|Column|project_flag|string(1)|Is this a project template?|
TMPLCATG|Column|process_flag|string(1)|Is this a process template?|
TMPLCATG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TMPLCATG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TMPLCATG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TMPLCATG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TMPLCATG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TMPLCATG|Column|delete_date|date|Deleted date. Client maintained.|
TPROJMAP|Column|session_id|integer|from Usession|
TPROJMAP|Column|context_id|integer|new|
TPROJMAP|Column|source_proj_id|integer|from Projwbs table|
TPROJMAP|Column|target_proj_id|integer|from Projwbs table|
TPROJMAP|Column|target_wbs_id|integer|from Projwbs table|
TRACKOFFLINEUSER|Column|trackofflineuser_id|integer|PK to TRACKOFFLINEUSER table|
TRACKOFFLINEUSER|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
TRACKOFFLINEUSER|Column|status|string(20)|Identifies the status of the users in Cloud database|
TRACKOFFLINEUSER|Column|offline_date|date|Date when the cloud users goes offline|
TRACKOFFLINEUSER|Column|last_online_date|date|Date when the cloud users syncs data from offline mode|
TRACKOFFLINEUSER|Column|hard_drive_code|string(40)|Computer hard drive identifier code|
TRACKOFFLINEUSER|Column|offline_data|blob|offline data in json format|
TRACKOFFLINEUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TRACKOFFLINEUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TRACKOFFLINEUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TRACKOFFLINEUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TRACKOFFLINEUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TRACKOFFLINEUSER|Column|delete_date|date|Deleted date. Client maintained.|
TRAKVIEW|Column|track_view_id|integer|Unique ID|
TRAKVIEW|Column|display_type|string(12)|Display type - grid / bar / gantt / time / resource-usage|
TRAKVIEW|Column|track_view_name|string(80)|Tracking view name|
TRAKVIEW|Column|web_view_flag|string(1)|Indicates whether this tracking view is for publishing onto project website|N'
TRAKVIEW|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
TRAKVIEW|Column|track_view_data|blob|Tracking view parameter settings stored as text string|
TRAKVIEW|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TRAKVIEW|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TRAKVIEW|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TRAKVIEW|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TRAKVIEW|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TRAKVIEW|Column|delete_date|date|Deleted date. Client maintained.|
TRSRCFIN|Column|fin_dates_id|integer|FK to FINDATEStable - identifies the financial period|
TRSRCFIN|Column|taskrsrc_id|integer|FK to TASKRSRC table - identifies the activity resource|
TRSRCFIN|Column|task_id|integer|FK to TASK table - identifies the activity|
TRSRCFIN|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TRSRCFIN|Column|act_qty|double(22,6)|Actual Labor Quantity|
TRSRCFIN|Column|act_cost|double(22,6)|Actual Labor Cost|
TRSRCFIN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TRSRCFIN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TRSRCFIN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TRSRCFIN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TRSRCFIN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TRSRCFIN|Column|delete_date|date|Deleted date. Client maintained.|
TRSRCFINX|Column|fin_dates_id|integer||
TRSRCFINX|Column|taskrsrc_id|integer||
TRSRCFINX|Column|resourcetype|string(24)||
TRSRCFINX|Column|wbsobjectid|integer||
TRSRCFINX|Column|create_date|date||sysdate
TRSRCFINX|Column|update_date|date||sysdate
TRSRCSUM|Column|taskrsrc_sum_id|integer|Unique ID|
TRSRCSUM|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TRSRCSUM|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
TRSRCSUM|Column|role_id|integer|FK to ROLES table - identifies the role|
TRSRCSUM|Column|skill_level|integer|Proficiency level|
TRSRCSUM|Column|overalloc_date|date|The first date for which the resource's allocation is above the resource's limit. Value is Null when resource is not overallocated within the time interval.|
TRSRCSUM|Column|spread_data|blob|Contains the spread data (time bins of cost and units) stored in a memo field|
TRSRCSUM|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TRSRCSUM|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TRSRCSUM|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TRSRCSUM|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TRSRCSUM|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TRSRCSUM|Column|delete_date|date|Deleted date. Client maintained.|
TRSRCSUMFN|Column|trsrc_sum_fin_id|integer|Unique ID|
TRSRCSUMFN|Column|fin_dates_id|integer|FK to FINDATES table - identifies the project|
TRSRCSUMFN|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TRSRCSUMFN|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
TRSRCSUMFN|Column|role_id|integer|FK to ROLES table - identifies the role|
TRSRCSUMFN|Column|taskrsrc_sum_id|integer|FK to TASKSUM table - identifies the task summary id|
TRSRCSUMFN|Column|act_qty|double(22,6)|Actual Labor Quantity|
TRSRCSUMFN|Column|act_cost|double(22,6)|Actual Labor Cost|
TRSRCSUMFN|Column|act_ot_qty|double(22,6)|Actual Labor OT Quantity|
TRSRCSUMFN|Column|act_reg_qty|double(22,6)|Actual Labor Reg Quantity|
TRSRCSUMFN|Column|act_ot_cost|double(22,6)|Actual Labor OT Cost|
TRSRCSUMFN|Column|act_reg_cost|double(22,6)|Actual Labor Reg Cost|
TRSRCSUMFN|Column|total_qty|double(22,6)|Total labor quantity|
TRSRCSUMFN|Column|total_cost|double(22,6)|Total cost|
TRSRCSUMFN|Column|remain_qty|double(22,6)|Remaining quantity|
TRSRCSUMFN|Column|remain_cost|double(22,6)|Remaining cost|
TRSRCSUMFN|Column|target_qty|double(22,6)|Planned units (hours)|
TRSRCSUMFN|Column|target_cost|double(22,6)|Target cost|
TRSRCSUMFN|Column|staffed_remain_qty|double(22,6)|Staffed remaining quantity|
TRSRCSUMFN|Column|unstaffed_remain_qty|double(22,6)|Unstaffed remaining quantity|
TRSRCSUMFN|Column|staffed_remain_cost|double(22,6)|Staffed remaining cost|
TRSRCSUMFN|Column|unstaffed_remain_cost|double(22,6)|Unstaffed remaining cost|
TRSRCSUMFN|Column|staffed_late_remain_qty|double(22,6)|Staffed late remaining quantity|
TRSRCSUMFN|Column|unstaffed_late_remain_qty|double(22,6)|Unstaffed late remaining quantity|
TRSRCSUMFN|Column|staffed_late_remain_cost|double(22,6)|Staffed late remaning cost|
TRSRCSUMFN|Column|unstaffed_late_remain_cost|double(22,6)|Unstaffed late remaining cost|
TRSRCSUMFN|Column|late_remain_qty|double(22,6)|Late remaining quantity|
TRSRCSUMFN|Column|late_remain_cost|double(22,6)|Late remaining cost|
TRSRCSUMFN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TRSRCSUMFN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TRSRCSUMFN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TRSRCSUMFN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TRSRCSUMFN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TRSRCSUMFN|Column|delete_date|date|Deleted date. Client maintained.|
TSAUDIT|Column|ts_audit_id|integer|Unique ID|
TSAUDIT|Column|audit_date|date|Timestamp for this audit record|
TSAUDIT|Column|rsrc_id|integer|FK to RSRC table - identifies the resource|
TSAUDIT|Column|rsrc_short_name|string(255)|Resource code|
TSAUDIT|Column|rsrc_name|string(255)|Resource name|
TSAUDIT|Column|ts_status_code|string(20)|Indicates whether timesheet currently is not started, active, submitted, approved or rejected|
TSAUDIT|Column|reg_hrs|double(22,6)|Hours|
TSAUDIT|Column|reg_ot_hrs|double(22,6)|Remaining overtime duration|
TSAUDIT|Column|pend_reg_hrs|double(22,6)|Pending hours|
TSAUDIT|Column|pend_reg_ot_hrs|double(22,6)|Pending overtime hours|
TSAUDIT|Column|oh_hrs|double(22,6)|Overtime hours|
TSAUDIT|Column|oh_ot_hrs|double(22,6)|Overhead overtime hours|
TSAUDIT|Column|pend_oh_hrs|double(22,6)|Pending overhead hours|
TSAUDIT|Column|pend_oh_ot_hrs|double(22,6)|Pending oerhead overtime hours|
TSAUDIT|Column|ts_id|integer|Unique ID|
TSAUDIT|Column|ts_start_date|date|Start of time period|
TSAUDIT|Column|ts_end_date|date|Timesheet period finish date|
TSAUDIT|Column|proj_id|integer|FK to PROJECT table - identifies the project|
TSAUDIT|Column|proj_short_name|string(40)|Project code|
TSAUDIT|Column|ts_task_status|string(20)|Task Status|
TSAUDIT|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
TSAUDIT|Column|user_name|string(255)|Login name for user|
TSAUDIT|Column|approving_as|string(50)|Role approving|
TSDATES|Column|ts_id|integer|Unique ID|
TSDATES|Column|start_date|date|Start of time period|
TSDATES|Column|end_date|date|Timesheet period finish date|
TSDATES|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TSDATES|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TSDATES|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TSDATES|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TSDATES|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TSDATES|Column|delete_date|date|Deleted date. Client maintained.|
TSDELEGATE|Column|ts_delegate_id|integer|Unique ID|
TSDELEGATE|Column|user_id|integer|Approval user id also FK to USERS|
TSDELEGATE|Column|ts_delegate_user_id|integer|Delegate user id also FK to users|
TSDELEGATE|Column|proj_id|integer|FK to PROJECT|
TSDELEGATE|Column|active_flag|string(1)|Flag|N'
TSDELEGATE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
TSDELEGATE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
TSDELEGATE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
TSDELEGATE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
TSDELEGATE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
TSDELEGATE|Column|delete_date|date|Deleted date. Client maintained.|
UACCESS|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
UACCESS|Column|proj_id|integer|FK to PROJECT table - identifies the project|
UACCESS|Column|access_flag|string(1)|Extended flag for full hierarchy entries|Y'
UACCESS|Column|wbs_id|integer|FK to PROJWBS|
UACCESS|Column|parent_wbs_id|integer|FK to PROJWBS table - identifies parent in WBS hierarchy|
UDFCODE|Column|udf_code_id|integer|Unique identifier|
UDFCODE|Column|udf_type_id|integer|FK to UDFTYPE|
UDFCODE|Column|seq_num|integer|Order of values|
UDFCODE|Column|short_name|string(60)|Code Value|
UDFCODE|Column|udf_code_name|string(120)|Description of code|
UDFCODE|Column|parent_udf_code_id|integer|Parent for Hierarchical codes|
UDFCODE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
UDFCODE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
UDFCODE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
UDFCODE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
UDFCODE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
UDFCODE|Column|delete_date|date|Deleted date. Client maintained.|
UDFCODEX|Column|udf_code_id|integer||
UDFCODEX|Column|codetypetitle|string(255)||
UDFCODEX|Column|issecurecode|string(1)||
UDFCODEX|Column|create_date|date||sysdate
UDFCODEX|Column|update_date|date||sysdate
UDFTYPE|Column|udf_type_id|integer|Unique identifier|
UDFTYPE|Column|table_name|string(30)|Name of database table where column resides|
UDFTYPE|Column|udf_type_name|string(32)|User defined field name|
UDFTYPE|Column|udf_type_label|string(40)|Label for column|
UDFTYPE|Column|logical_data_type|string(20)|User defined label|
UDFTYPE|Column|super_flag|string(1)|Super Code Flag|N'
UDFTYPE|Column|udf_code_short_len|integer|Max Length of Code Values|
UDFTYPE|Column|formula|string(4000)|Formula for Calculated field for UDF|
UDFTYPE|Column|indicator_expression|string(4000)|Indicator expression for Calculated UDF|
UDFTYPE|Column|disp_data_flag|string(1)|Display Data Value Flag|Y'
UDFTYPE|Column|disp_indicator_flag|string(1)|Display Indicator Flag|Y'
UDFTYPE|Column|summary_indicator_expression|string(4000)|Summary Indicator expression for Calculated field UDF|
UDFTYPE|Column|summary_method|string(20)|Calculation for Summary Rows for Calculated field for UDF|
UDFTYPE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
UDFTYPE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
UDFTYPE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
UDFTYPE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
UDFTYPE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
UDFTYPE|Column|delete_date|date|Deleted date. Client maintained.|
UDFVALUE|Column|udf_type_id|integer|FK to UDFTYPE Table|
UDFVALUE|Column|fk_id|integer|Generic foreign key to appropriate table. No constrained|
UDFVALUE|Column|proj_id|integer|FK to PROJECT table (if appropriate) for performance|
UDFVALUE|Column|udf_date|date|Date value|
UDFVALUE|Column|udf_text|string(255)|String value|
UDFVALUE|Column|udf_number|number|Generic numeric value|
UDFVALUE|Column|udf_code_id|integer|FK to UDFCODE (if a Code Type)|
UDFVALUE|Column|table_name|string(30)|Name of database table where column resides|
UDFVALUE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
UDFVALUE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
UDFVALUE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
UDFVALUE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
UDFVALUE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
UDFVALUE|Column|delete_date|date|Deleted date. Client maintained.|
UDFVALUEX|Column|udf_type_id|integer||
UDFVALUEX|Column|fk_id|integer||
UDFVALUEX|Column|subjectarea|string(48)||
UDFVALUEX|Column|datatype|string(24)||
UDFVALUEX|Column|issecurecode|string(1)||
UDFVALUEX|Column|create_date|date||sysdate
UDFVALUEX|Column|update_date|date||sysdate
UEVNTREG|Column|user_id|integer|user id|
UEVNTREG|Column|app_name|string(255)|Application Name|
UEVNTREG|Column|operation_name|string(255)|Function Being Performed|
UEVNTREG|Column|action_name|string(255)|Action Primavera_event can perform|
UEVNTREG|Column|action_level|integer|Level which action is performed|
UEVNTREG|Column|user_name|string(255)|De-normalize user_name to avoid join|
UEVNTREG|Column|event_reg_data|string(4000)|Addtl data needed to process event|
UMEASURE|Column|unit_id|integer|Unique ID|
UMEASURE|Column|seq_num|integer|Sequence Number|
UMEASURE|Column|unit_name|string(100)|Unit Name|
UMEASURE|Column|unit_abbrev|string(16)|Unit abbreviation|
UMEASURE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
UMEASURE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
UMEASURE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
UMEASURE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
UMEASURE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
UMEASURE|Column|delete_date|date|Deleted date. Client maintained.|
UPKLIST|Column|session_id|integer|Unique ID|
UPKLIST|Column|context_id|integer|App. ID|
UPKLIST|Column|pk_id|integer|key from table accessed by user|
UPKLIST|Column|pk2_id|integer|key from table accessed by user with multi-part keys|
USERCOL|Column|user_col_id|integer|Unique identifier|
USERCOL|Column|table_name|string(16)|Name of database table where column resides|
USERCOL|Column|logical_data_type|string(20)|Logical data type for column|
USERCOL|Column|user_col_name|string(32)|Name of column|
USERCOL|Column|user_col_label|string(40)|Label for column|
USERCOL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERCOL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERCOL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERCOL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERCOL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERCOL|Column|delete_date|date|Deleted date. Client maintained.|
USERDATA|Column|user_data_id|integer|Unique ID|
USERDATA|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USERDATA|Column|topic_name|string(20)|Topic for user data. Combination of user_id and topic_name unique.|
USERDATA|Column|user_data|blob|User settings/preferences for this topic|
USERDATA|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERDATA|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERDATA|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERDATA|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERDATA|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERDATA|Column|delete_date|date|Deleted date. Client maintained.|
USERENG|Column|user_eng_id|integer|Unique ID|
USERENG|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USERENG|Column|db_engine_type|string(20)|Database engine type (concatenated with the application suite type): ie, P3e_PM / TP_PM / TP_MM, etc. This is a static type.|
USERENG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERENG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERENG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERENG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERENG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERENG|Column|delete_date|date|Deleted date. Client maintained.|
USEROBS|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USEROBS|Column|obs_id|integer|FK to OBS table - identifies the OBS within the project|
USEROBS|Column|prof_id|integer|FK to PROFILE table - identifies global security profile for the user|
USEROBS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USEROBS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USEROBS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USEROBS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USEROBS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USEROBS|Column|delete_date|date|Deleted date. Client maintained.|
USEROBSX|Column|user_id|integer||
USEROBSX|Column|obs_id|integer||
USEROBSX|Column|obsname|string(255)||
USEROBSX|Column|profilename|string(255)||
USEROBSX|Column|username|string(255)||
USEROBSX|Column|create_date|date||sysdate
USEROBSX|Column|update_date|date||sysdate
USEROPEN|Column|user_open_id|integer|Unique ID|
USEROPEN|Column|user_open_name|string(255)|Name of this set to open that is unique for each user.|
USEROPEN|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USEROPEN|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USEROPEN|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USEROPEN|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USEROPEN|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USEROPEN|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USEROPEN|Column|delete_date|date|Deleted date. Client maintained.|
USERS|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USERS|Column|global_flag|string(1)|Identifies users who are also entered in the master consolidation database|N'
USERS|Column|email_type|string(16)|Email type for user - Internet or MAPI|ET_Internet'
USERS|Column|user_name|string(255)|Login name for user|
USERS|Column|prof_id|integer|FK to PROFILE table - identifies global security profile for the user|
USERS|Column|curr_id|integer|FK to CURRTYPE table - identifies the user's view currency|1
USERS|Column|all_rsrc_access_flag|string(1)|Does user have access to all resources.|N'
USERS|Column|report_user_flag|string(1)|Does the user have access to Enterprise Reporting Database|N'
USERS|Column|guid|string(22)|Global unique ID|
USERS|Column|email_srv_user_name|string(255)|Email server login name|
USERS|Column|office_phone|string(32)|User's office phone number|
USERS|Column|actual_name|string(255)|Personal name of user|
USERS|Column|email_send_server|string(120)|Outgoing email server|
USERS|Column|email_addr|string(255)|Return email address|
USERS|Column|email_srv_passwd|string(255)|Email server login password|
USERS|Column|passwd|string(255)|Login password for user|
USERS|Column|notify_prefs|string(255)|String of notification preferences|
USERS|Column|navi_view_id|integer|FK to NAVIVIEW table|
USERS|Column|override_naviview_flag|string(1)|Does the user have the ability to override their navigation view in MyPrimavera.|
USERS|Column|ui_view_pref_id|integer|FK to VIEWPREF table-unconstrained|
USERS|Column|cr_external_key|string(4000)|Content repository key|
USERS|Column|cr_user_name|string(255)|repository user name|
USERS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERS|Column|delete_date|date|Deleted date. Client maintained.|
USERS|Column|failed_login_attempts_cnt|integer|Count of failed login attempts|0
USERS|Column|systemuser|string(1)|Does user have access to all resources.|N'
USERSET|Column|namespace|string(255)|Grouping of parameter|
USERSET|Column|setting_name|string(255)|Name of Setting|
USERSET|Column|setting_value|string(4000)|Actual Value of setting|
USERSET|Column|user_id|integer|User Specific setting|
USERSET|Column|userset_blob|blob|store data whose value exceeds 4000 char|
USERSET|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERSET|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERSET|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERSET|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERSET|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERSET|Column|delete_date|date|Deleted date. Client maintained.|
USERSX|Column|user_id|integer||
USERSX|Column|respectactivitydurationtype|string(255)||
USERSX|Column|assignmentstaffingpreference|string(33)||
USERSX|Column|currencyid|string(255)||
USERSX|Column|currencyname|string(255)||
USERSX|Column|financialperiodendobjectid|integer||
USERSX|Column|financialperiodstartobjectid|integer||
USERSX|Column|newprojectdurationtype|string(33)||
USERSX|Column|ratesourcepreference|string(33)||
USERSX|Column|lastprojectsecuritydate|date||
USERSX|Column|lastresourcesecuritydate|date||
USERSX|Column|lastglobalsecuritydate|date||
USERSX|Column|issuperuser|string(1)|Identifies super user for security|N'
USERSX|Column|create_date|date||sysdate
USERSX|Column|update_date|date||sysdate
USERWKSP|Column|user_id|integer|Unique ID|
USERWKSP|Column|workspace_id|integer|FK to Workspace table|
USERWKSP|Column|proj_id|integer|FK to Project table|
USERWKSP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USERWKSP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USERWKSP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USERWKSP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USERWKSP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USERWKSP|Column|delete_date|date|Deleted date. Client maintained.|
USER_ACCEPTANCE_CONSENT|Column|user_id|integer|FK to Users table - identifies user id|
USER_ACCEPTANCE_CONSENT|Column|status|integer|Status of the User insrted in this table|
USER_ACCEPTANCE_CONSENT|Column|modified_date|date|Data modified by the user|sysdate
USER_ACCEPTANCE_CONSENT|Column|consent_type|integer|Consent Type|
USER_ACCEPTANCE_CONSENT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USER_ACCEPTANCE_CONSENT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USER_ACCEPTANCE_CONSENT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USER_ACCEPTANCE_CONSENT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USER_ACCEPTANCE_CONSENT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USER_ACCEPTANCE_CONSENT|Column|delete_date|date|Deleted date. Client maintained.|
USESSAUD|Column|session_id|integer|Unique ID|
USESSAUD|Column|login_date|date|The time the application logged in|
USESSAUD|Column|logout_date|date|Last active time of the application|
USESSAUD|Column|last_active_time|date|Last active time of the application|
USESSAUD|Column|user_name|string(255)|Computer host name|
USESSAUD|Column|user_id|integer|User being audited|
USESSAUD|Column|remote_client_ip|string(40)|Identifies the remote web client ip address|
USESSAUD|Column|host_name|string(50)|The name of the application logged in|
USESSAUD|Column|app_name|string(25)|The name of the application logged in|
USESSAUD|Column|hard_drive_code|string(40)|Computer hard drive identifier code|
USESSAUD|Column|db_engine_type|string(20)|Database engine type (concatenated with the application suite type): ie, P3e_PM / TP_PM / TP_MM, etc. This is a static type.|
USESSAUD|Column|os_user_name|string(255)|Operating system login name for user|
USESSION|Column|session_id|integer|Unique ID|
USESSION|Column|login_time|date|The time the application logged in|
USESSION|Column|last_active_time|date|Last active time of the application|
USESSION|Column|host_name|string(50)|Computer host name|
USESSION|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
USESSION|Column|process_num|integer|Process number for the application running on the host computer|
USESSION|Column|app_name|string(25)|The name of the application logged in|
USESSION|Column|hard_drive_code|string(40)|Computer hard drive identifier code|
USESSION|Column|db_engine_type|string(20)|Database engine type (concatenated with the application suite type): ie, P3e_PM / TP_PM / TP_MM, etc. This is a static type.|
USESSION|Column|os_user_name|string(255)|Operating system login name for user|
USESSION|Column|vdb_instance_guid|string(22)|Tracks a VDB engine instance; when going multiuser, if an engine is destroyed, it can quickly free all these rows with one query|
USESSION|Column|spid|integer|RDBMS session id to match database session with primavera session|
USESSION|Column|operation_name|string(255)|operation name to track heavy hitter events to avoid being deleted by usession cleanup|
USESSION|Column|operation_start_date|date|operation start date|
USESSION|Column|long_operation_flag|string(1)|operation flag|N'
USESSION|Column|force_logout_flag|string(1)|Identifies that this user session has been requested to be logged out forcefully|N'
USESSION|Column|remote_client_ip|string(40)|Identifies the remote web client ip address|
USESSION|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USESSION|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USESSION|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USESSION|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USESSION|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USESSION|Column|delete_date|date|Deleted date. Client maintained.|
USROPNVAL|Column|user_open_id|integer|FK to USEROPEN|
USROPNVAL|Column|pk_id|integer|FK to related open tables based on type|
USROPNVAL|Column|usropn_type|string(20)|Type of related table|
USROPNVAL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
USROPNVAL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
USROPNVAL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
USROPNVAL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
USROPNVAL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
USROPNVAL|Column|delete_date|date|Deleted date. Client maintained.|
VIEWPREF|Column|view_pref_id|integer|Unique ID|
VIEWPREF|Column|view_pref_name|string(255)|View name|
VIEWPREF|Column|view_pref_type|string(20)|Type of view|
VIEWPREF|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
VIEWPREF|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
VIEWPREF|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
VIEWPREF|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
VIEWPREF|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
VIEWPREF|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
VIEWPREF|Column|delete_date|date|Deleted date. Client maintained.|
VIEWPROP|Column|view_id|integer|Unique ID|
VIEWPROP|Column|view_name|string(40)|View name|
VIEWPROP|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
VIEWPROP|Column|proj_id|integer|FK to PROJECT table|
VIEWPROP|Column|view_type|string(20)|Type of view|
VIEWPROP|Column|view_data|blob|View parameter values stored as text string|
VIEWPROP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
VIEWPROP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
VIEWPROP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
VIEWPROP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
VIEWPROP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
VIEWPROP|Column|delete_date|date|Deleted date. Client maintained.|
VWPREFDASH|Column|dashboard_id|integer|PK and FK to DASHBOARD TABLE|
VWPREFDASH|Column|view_pref_id|integer|PK,FK to VIEWPREF table|
VWPREFDASH|Column|seq_num|integer|Sequence Number|
VWPREFDASH|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
VWPREFDASH|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
VWPREFDASH|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
VWPREFDASH|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
VWPREFDASH|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
VWPREFDASH|Column|delete_date|date|Deleted date. Client maintained.|
VWPREFDATA|Column|view_pref_id|integer|Unique ID|
VWPREFDATA|Column|view_pref_key|string(255)|Key name|
VWPREFDATA|Column|view_pref_value|string(4000)|view value|
VWPREFDATA|Column|view_pref_value_blob|blob|store data whose value exceeds 4000 char|
VWPREFDATA|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
VWPREFDATA|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
VWPREFDATA|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
VWPREFDATA|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
VWPREFDATA|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
VWPREFDATA|Column|delete_date|date|Deleted date. Client maintained.|
VWPREFUSER|Column|view_pref_id|integer|Unique ID|
VWPREFUSER|Column|user_id|integer|FK to USERS table - identifies user who owns the view|
VWPREFUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
VWPREFUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
VWPREFUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
VWPREFUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
VWPREFUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
VWPREFUSER|Column|delete_date|date|Deleted date. Client maintained.|
WBRSCAT|Column|wbrs_cat_id|integer|PK for WBRSCAT|
WBRSCAT|Column|wbrs_cat_name|string(36)|resource planning name|
WBRSCAT|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBRSCAT|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBRSCAT|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBRSCAT|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBRSCAT|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBRSCAT|Column|delete_date|date|Deleted date. Client maintained.|
WBSBUDG|Column|wbs_budg_id|integer|Unique internal ID|
WBSBUDG|Column|proj_id|integer|FK to PROJECT table - identifies the project|
WBSBUDG|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
WBSBUDG|Column|start_date|date|Start of time period|
WBSBUDG|Column|spend_cost|double(22,6)|Spending plan|
WBSBUDG|Column|benefit_cost|double(22,6)|Benefit Plan|
WBSBUDG|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSBUDG|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSBUDG|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSBUDG|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSBUDG|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSBUDG|Column|delete_date|date|Deleted date. Client maintained.|
WBSBUDGX|Column|wbs_budg_id|integer||
WBSBUDGX|Column|epsid|string(255)||
WBSBUDGX|Column|epsname|string(255)||
WBSBUDGX|Column|epsobjectid|integer||
WBSBUDGX|Column|projectid|string(255)||
WBSBUDGX|Column|wbscode|string(255)||
WBSBUDGX|Column|wbsname|string(255)||
WBSBUDGX|Column|create_date|date||sysdate
WBSBUDGX|Column|update_date|date||sysdate
WBSHIERARCHY|Column|parentobjectid|integer||
WBSHIERARCHY|Column|parentprojectid|integer||
WBSHIERARCHY|Column|parentsequencenumber|integer||
WBSHIERARCHY|Column|parentname|string(100)||
WBSHIERARCHY|Column|parentid|string(40)||
WBSHIERARCHY|Column|childobjectid|integer||
WBSHIERARCHY|Column|childprojectid|integer||
WBSHIERARCHY|Column|childsequencenumber|integer||
WBSHIERARCHY|Column|childname|string(100)||
WBSHIERARCHY|Column|childid|string(40)||
WBSHIERARCHY|Column|parentlevelsbelowroot|integer||
WBSHIERARCHY|Column|childlevelsbelowroot|integer||
WBSHIERARCHY|Column|levelsbetween|integer||
WBSHIERARCHY|Column|childhaschildren|string(1)||
WBSHIERARCHY|Column|fullpathname|string(4000)||
WBSHIERARCHY|Column|update_date|date|Audit field|sysdate
WBSMEMO|Column|wbs_memo_id|integer|Unique ID|
WBSMEMO|Column|proj_id|integer|FK to PROJECT table - identifies the project|
WBSMEMO|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
WBSMEMO|Column|memo_type_id|integer|FK to MEMOTYPE table - identifies the notebook topic|
WBSMEMO|Column|wbs_memo|blob|Notebook contents stored as text string|
WBSMEMO|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSMEMO|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSMEMO|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSMEMO|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSMEMO|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSMEMO|Column|delete_date|date|Deleted date. Client maintained.|
WBSMEMOX|Column|wbs_memo_id|integer||
WBSMEMOX|Column|epsid|string(255)||
WBSMEMOX|Column|epsname|string(255)||
WBSMEMOX|Column|epsobjectid|integer||
WBSMEMOX|Column|notebooktopicname|string(255)||
WBSMEMOX|Column|projectid|string(255)||
WBSMEMOX|Column|rawtextnote|clob||
WBSMEMOX|Column|wbscode|string(255)||
WBSMEMOX|Column|wbsname|string(255)||
WBSMEMOX|Column|create_date|date||sysdate
WBSMEMOX|Column|update_date|date||sysdate
WBSREVIEWERS|Column|wbsreviewers_id|integer|identifies the WBSREVIEWERS|
WBSREVIEWERS|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
WBSREVIEWERS|Column|status_reviewer|integer|User reviewing status|
WBSREVIEWERS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSREVIEWERS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSREVIEWERS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSREVIEWERS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSREVIEWERS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSREVIEWERS|Column|delete_date|date|Deleted date. Client maintained.|
WBSREVIEWSTATUS|Column|wbsreviewstatus_id|integer|identifies the WBS Review status id|
WBSREVIEWSTATUS|Column|wbs_id|integer|identifies the WBS|
WBSREVIEWSTATUS|Column|status_reviewer|integer|User reviewing status|
WBSREVIEWSTATUS|Column|fk_id|integer|identifies the transaction id in chg tables|
WBSREVIEWSTATUS|Column|table_name|string(30)|Name of database table where column resides|
WBSREVIEWSTATUS|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSREVIEWSTATUS|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSREVIEWSTATUS|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSREVIEWSTATUS|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSREVIEWSTATUS|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSREVIEWSTATUS|Column|delete_date|date|Deleted date. Client maintained.|
WBSRSRC|Column|wbsrsrc_id|integer|PK for WBSRSRC|
WBSRSRC|Column|wbs_id|integer|FK to PROJWBS|
WBSRSRC|Column|rsrc_id|integer|FK to RSRC|
WBSRSRC|Column|proj_id|integer|FK to project table|
WBSRSRC|Column|committed_flag|string(1)|Is this resource committed|Y'
WBSRSRC|Column|start_date|date|Start Date of assigment|
WBSRSRC|Column|end_date|date|End Date of assigment|
WBSRSRC|Column|auto_compute_dates_flag|string(1)|Resource assignment is tied to life of the project|N'
WBSRSRC|Column|role_id|integer|FK to ROLE|
WBSRSRC|Column|rsrc_request_data|string(4000)|Implement Resource Requests functionality|
WBSRSRC|Column|allocation_pct|double(22,2)|allocation in resource planning spreadsheet|
WBSRSRC|Column|wbrs_cat_id|integer|FK for WBRSCAT|
WBSRSRC|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSRSRC|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSRSRC|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSRSRC|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSRSRC|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSRSRC|Column|delete_date|date|Deleted date. Client maintained.|
WBSRSRCX|Column|wbsrsrc_id|integer||
WBSRSRCX|Column|projectid|string(255)||
WBSRSRCX|Column|resourcename|string(255)||
WBSRSRCX|Column|rolename|string(255)||
WBSRSRCX|Column|status|string(24)||
WBSRSRCX|Column|wbscode|string(255)||
WBSRSRCX|Column|create_date|date||sysdate
WBSRSRCX|Column|update_date|date||sysdate
WBSRSRC_QTY|Column|wbsrsrc_id|integer|PK for WBSRSRC|
WBSRSRC_QTY|Column|week_start|date|Week Start Date for Bucket|
WBSRSRC_QTY|Column|month_start|date|Month Start Date for Bucket|
WBSRSRC_QTY|Column|qty|double(22,6)|Quantity Bucket.|
WBSRSRC_QTY|Column|fin_dates_id1|integer|FK to FINDATES|
WBSRSRC_QTY|Column|fin_qty1|double(22,6)|Financial Quantity Bucket.|
WBSRSRC_QTY|Column|fin_dates_id2|integer|FK to FINDATES|
WBSRSRC_QTY|Column|fin_qty2|double(22,6)|Financial Quantity Bucket.|
WBSRSRC_QTY|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSRSRC_QTY|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSRSRC_QTY|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSRSRC_QTY|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSRSRC_QTY|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSRSRC_QTY|Column|delete_date|date|Deleted date. Client maintained.|
WBSRSRC_QTYX|Column|wbsrsrc_id|integer||
WBSRSRC_QTYX|Column|week_start|date||
WBSRSRC_QTYX|Column|month_start|date||
WBSRSRC_QTYX|Column|committedflag|string(1)||
WBSRSRC_QTYX|Column|projectobjectid|integer||
WBSRSRC_QTYX|Column|resourceobjectid|integer||
WBSRSRC_QTYX|Column|wbsobjectid|integer||
WBSRSRC_QTYX|Column|create_date|date||sysdate
WBSRSRC_QTYX|Column|update_date|date||sysdate
WBSSPREAD|Column|objectid|integer||
WBSSPREAD|Column|parentobjectid|integer||
WBSSPREAD|Column|code|string(40)||
WBSSPREAD|Column|name|string(100)||
WBSSPREAD|Column|projectobjectid|integer||
WBSSPREAD|Column|obsobjectid|integer||
WBSSPREAD|Column|obsname|string(100)||
WBSSPREAD|Column|startdate|date||
WBSSPREAD|Column|enddate|date||
WBSSPREAD|Column|actuallaborunits|double(13,6)||
WBSSPREAD|Column|actualnonlaborunits|double(13,6)||
WBSSPREAD|Column|atcompletionlaborunits|double(13,6)||
WBSSPREAD|Column|atcompletionnonlaborunits|double(13,6)||
WBSSPREAD|Column|baselineplannedlaborunits|double(13,6)||
WBSSPREAD|Column|baselineplannednonlaborunits|double(13,6)||
WBSSPREAD|Column|earnedvaluelaborunits|double(13,6)||
WBSSPREAD|Column|estimateatcompletionlaborunits|double(13,6)||
WBSSPREAD|Column|estimatetocompletelaborunits|double(13,6)||
WBSSPREAD|Column|plannedlaborunits|double(13,6)||
WBSSPREAD|Column|plannednonlaborunits|double(13,6)||
WBSSPREAD|Column|plannedvaluelaborunits|double(13,6)||
WBSSPREAD|Column|remaininglaborunits|double(13,6)||
WBSSPREAD|Column|remainingnonlaborunits|double(13,6)||
WBSSPREAD|Column|actualcost|double(13,6)||
WBSSPREAD|Column|actualexpensecost|double(13,6)||
WBSSPREAD|Column|actuallaborcost|double(13,6)||
WBSSPREAD|Column|actualmaterialcost|double(13,6)||
WBSSPREAD|Column|actualnonlaborcost|double(13,6)||
WBSSPREAD|Column|actualtotalcost|double(13,6)||
WBSSPREAD|Column|atcompletionexpensecost|double(13,6)||
WBSSPREAD|Column|atcompletionlaborcost|double(13,6)||
WBSSPREAD|Column|atcompletionmaterialcost|double(13,6)||
WBSSPREAD|Column|atcompletionnonlaborcost|double(13,6)||
WBSSPREAD|Column|atcompletiontotalcost|double(13,6)||
WBSSPREAD|Column|baselineplannedexpensecost|double(13,6)||
WBSSPREAD|Column|baselineplannedlaborcost|double(13,6)||
WBSSPREAD|Column|baselineplannedmaterialcost|double(13,6)||
WBSSPREAD|Column|baselineplannednonlaborcost|double(13,6)||
WBSSPREAD|Column|baselineplannedtotalcost|double(13,6)||
WBSSPREAD|Column|earnedvaluecost|double(13,6)||
WBSSPREAD|Column|estimateatcompletioncost|double(13,6)||
WBSSPREAD|Column|estimatetocompletecost|double(13,6)||
WBSSPREAD|Column|plannedexpensecost|double(13,6)||
WBSSPREAD|Column|plannedlaborcost|double(13,6)||
WBSSPREAD|Column|plannedmaterialcost|double(13,6)||
WBSSPREAD|Column|plannednonlaborcost|double(13,6)||
WBSSPREAD|Column|plannedtotalcost|double(13,6)||
WBSSPREAD|Column|plannedvaluecost|double(13,6)||
WBSSPREAD|Column|remainingexpensecost|double(13,6)||
WBSSPREAD|Column|remaininglaborcost|double(13,6)||
WBSSPREAD|Column|remainingmaterialcost|double(13,6)||
WBSSPREAD|Column|remainingnonlaborcost|double(13,6)||
WBSSPREAD|Column|remainingtotalcost|double(13,6)||
WBSSTEP|Column|wbs_step_id|integer|Unique ID|
WBSSTEP|Column|proj_id|integer|FK to PROJECT table - identifies the project|
WBSSTEP|Column|wbs_id|integer|FK to PROJWBS table - identifies the WBS|
WBSSTEP|Column|seq_num|integer|Sequence number for sorting|
WBSSTEP|Column|complete_flag|string(1)|Indicates step has been completed|N'
WBSSTEP|Column|step_name|string(120)|Descriptive name of WBS milestone|
WBSSTEP|Column|step_wt|double(22,2)|Relative weight or contribution of step Weight|
WBSSTEP|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WBSSTEP|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WBSSTEP|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WBSSTEP|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WBSSTEP|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WBSSTEP|Column|delete_date|date|Deleted date. Client maintained.|
WBSSTEPX|Column|wbs_step_id|integer||
WBSSTEPX|Column|projectid|string(255)||
WBSSTEPX|Column|wbscode|string(255)||
WBSSTEPX|Column|wbsname|string(255)||
WBSSTEPX|Column|create_date|date||sysdate
WBSSTEPX|Column|update_date|date||sysdate
WKFLTMPL|Column|wkfl_tmpl_id|integer|Unique ID|
WKFLTMPL|Column|template_name|string(255)|Name of the template|
WKFLTMPL|Column|project_flag|string(1)|Is this a project template?|
WKFLTMPL|Column|wk_external_key|string(255)|External Workflow Key|
WKFLTMPL|Column|tmplcatg_catg_id|integer|Optional FK to TMPLCATG|
WKFLTMPL|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WKFLTMPL|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WKFLTMPL|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WKFLTMPL|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WKFLTMPL|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WKFLTMPL|Column|delete_date|date|Deleted date. Client maintained.|
WKFLUSER|Column|work_flow_id|integer|FK to WORKFLOW|
WKFLUSER|Column|user_id|integer|FK to USERS|
WKFLUSER|Column|stage_num|integer|Current stage number in workflow.|
WKFLUSER|Column|comments|string(4000)|Comments from user for this stage|
WKFLUSER|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WKFLUSER|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WKFLUSER|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WKFLUSER|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WKFLUSER|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WKFLUSER|Column|delete_date|date|Deleted date. Client maintained.|
WORKFLOW|Column|work_flow_id|integer|PK for PROJINIT.|
WORKFLOW|Column|proj_id|integer|FK to project table|
WORKFLOW|Column|workflow_name|string(255)|Name of the workflow.|
WORKFLOW|Column|external_key|string(512)|Key into colaboration vendor (iManage)|
WORKFLOW|Column|stage_num|integer|Current stage number in workflow.|
WORKFLOW|Column|status|string(15)|Current initiation status.|
WORKFLOW|Column|existing_project_flag|string(1)|Is the workflow for an existing project?|N'
WORKFLOW|Column|stage_name|string(255)|Store stage name from iManage|
WORKFLOW|Column|stage_modified_flag|string(1)|Has current stage been modified.|N'
WORKFLOW|Column|initiated_date|date|Date the workflow was initiated|sysdate
WORKFLOW|Column|workspace_id|integer|FK to workpace table|
WORKFLOW|Column|user_id|integer|FK to User table for project champion.|
WORKFLOW|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WORKFLOW|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WORKFLOW|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WORKFLOW|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WORKFLOW|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WORKFLOW|Column|delete_date|date|Deleted date. Client maintained.|
WORKSPACE|Column|workspace_id|integer|Primay Key|
WORKSPACE|Column|workspace_type|string(12)|Type of Workspace (project or sub-space)|
WORKSPACE|Column|proj_id|integer|FK to PROJECT|
WORKSPACE|Column|workspace_name|string(255)|Workspace Name|
WORKSPACE|Column|workspace_prefs|blob|Workspace Preferences|
WORKSPACE|Column|cr_external_key|string(4000)|Content repository key|
WORKSPACE|Column|update_date|date|Refresh audit field of last date updated. Trigger maintained.|
WORKSPACE|Column|update_user|string(255)|Refresh audit field of last user updated. Trigger maintained.|
WORKSPACE|Column|create_date|date|Refresh audit field for date record created. Trigger maintained.|
WORKSPACE|Column|create_user|string(255)|Refresh audit field for user that created the record. Trigger maintained.|
WORKSPACE|Column|delete_session_id|integer|Deleted by session id. Client maintained.|
WORKSPACE|Column|delete_date|date|Deleted date. Client maintained.|
WRK_LOG_RESULTS|Column|spid|integer||
WRK_LOG_RESULTS|Column|seq_num|integer||
WRK_LOG_RESULTS|Column|log_message|string(4000)||
