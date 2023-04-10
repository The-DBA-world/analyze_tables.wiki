Welcome to the analyze_tables wiki!

````sql
[oracle@localhost Backup]$ sh analyze_tables.sh

=======================================================
This script Gathers object stats using ANALYZE command.
=======================================================


Please Enter the location where you want keep staging script: [Default is: /home/oracle]
============================================================
/u02/Backup

Enter the SCHEMA NAME you want to ANALYZE its tables:
====================================================
MDSYS

spool analyze.log

Analyze table MDSYS.EXT_TAB_ELLIPSOIDS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_ELLIPSOIDS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_DATUMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_DATUMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_MEASURE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_UNITS_OF_MEASURE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_REF_SYS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_REF_SYS_1 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_REF_SYS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_COORD_SYS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_SYS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_AXES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_AXES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_AXIS_NAMES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_AXIS_NAMES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_COORD_OPS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OPS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_OP_PATHS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_PATHS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_PREFERRED_OPS_SYSTEM compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_PREFERRED_OPS_SYSTEM compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_OP_METHODS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_METHODS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_OP_PARAMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_PARAMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_PARAM_VALS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_PARAM_VALS_1 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_PARAM_VALS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_OP_PARAM_USE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_PARAM_USE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_CS_SRS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_CS_SRS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.EXT_TAB_PRIME_MERIDIANS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_PRIME_MERIDIANS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_COORD_OP_PARAM_VALS_EXT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_CRS_GEOGRAPHIC_PLUS_HEIGHT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_ELLIPSOIDS_OLD_SNAPSHOT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_PROJECTIONS_OLD_SNAPSHOT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_DATUMS_OLD_SNAPSHOT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.MD$RELATE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_STYLES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_XML_SCHEMAS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_FEATURE_USAGE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OPENLSSERVICES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_CATEGORY_TYPES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OPENLS_NAMESPACES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OPENLS_CLASSIFICATIONS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OPENLS_NODES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_XSD_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GEOR_XMLSCHEMA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TIN_PC_SEQ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TIN_PC_SYSDATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GEOM_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SRSNAMESPACE_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_PREFERRED_OPS_USER compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.NTV2_XML_DATA compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_SRIDS_BY_URN compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_SRIDS_BY_URN_PATTERN compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_SOURCE_TARGET_PATCHES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_XDB_RESOURCES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_INDEX_AGGREGATES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_INDEX_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_INDEX_HISTOGRAM_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_DIST_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_DIAG_MESSAGES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_LRS_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TOPO_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OGIS_SPATIAL_REFERENCE_SYSTEMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OGIS_GEOMETRY_COLUMNS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_MAPS_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_THEMES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_CACHED_MAPS_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_ANNOTATION_TEXT_METADATA compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPE$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPETAGS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATUREINSTANCEMETADATA$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_CAPABILITIESINFO$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPECOMPLEXTAGS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPEATTRS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPESIMPLETAGATTRS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FTTYPECOMPLEXTAGATTRS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_PROC_MAP$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPEXMLCOLINFO$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETYPENESTEDSDOS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETABLEMDUPDATED$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FEATURETABLEUPDATED$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.R_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_FTXSDINFO$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_SRS$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.CURRENTSESSIONTOKENMAP_T$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.TOKENSESSIONMAP_T$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.ROWTOKENMAP_T$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.WFS_TRG_TABLE_TEMP$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OPENLS_XPATHS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_BUSINESS_CHAINS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_CATEGORIES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_BUSINESSES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_CATEGORIZATIONS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.OLS_DIR_SYNONYMS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_WS_CONFERENCE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_WS_CONFERENCE_RESULTS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_WS_CONFERENCE_PARTICIPANTS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.CSW_SERVICE_INFO compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_LIGHTSOURCES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_ANIMATIONS_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_VIEWFRAMES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_SCENES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_3DTHEMES_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_3DTXFMS_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GEOR_SYSDATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GEOR_PLUGIN_REGISTRY compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_CONSTRAINTS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_LOCKS_WM compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_USER_DATA compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_HISTORIES compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_TIMESTAMPS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NETWORK_FEATURE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.NDM_FINAL_PARTITION compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.NDM_PARTITION_TMP_2 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.NDM_PARTITION_TMP_3 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.FINAL_PARTITION compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.PARTITION_TMP_2 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.PARTITION_TMP_3 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NFE_MODEL_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NFE_MODEL_FTLAYER_REL compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_NFE_MODEL_WORKSPACE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.RDF_PARAM$_TBL compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_CS_CONTEXT_INFORMATION compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_ST_TOLERANCE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TTS_METADATA_TABLE compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TXN_JOURNAL_GTT compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TXN_JOURNAL_REG compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TXN_IDX_EXP_UPD_RGN compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TOPO_MAPS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TOPO_TRANSACT_DATA compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TOPO_RELATION_DATA compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_TOPO_DATA$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_WFS_LOCAL_TXNS compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GEOR_DDL__TABLE$$ compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_MOSAIC_0 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_MOSAIC_1 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_MOSAIC_2 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_MOSAIC_3 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_MOSAIC_CB compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_PARALLEL compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.SDO_GR_RDT_1 compute statistics  for table for all indexes for all indexed columns;
Analyze table MDSYS.RDF_PARAMETER compute statistics  for table for all indexes for all indexed columns;

Analyze table MDSYS.SDO_TXN_JOURNAL_REG partition (P1) COMPUTE STATISTICS for table  for all local indexes for all indexed columns;

spool off

exit

Do you want to START ANALYZING SCHEMA [MDSYS] TABLES NOW? [Y|N] [Y]
================================================================
y

START ANALYZING TABLES ...

Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.


Table analyzed.

The LOGFILE Location: /u02/Backup/analyze.log

````