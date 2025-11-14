# ETL DATA PIPELINE
Automated ETL pipeline routing PDX biodata submissions to partner-specific databases based on IP codes with comprehensive logging and error handling.

# Master PDX Biodata Database Engine - ETL Pipeline

This automated ETL (Extract, Transform, Load) pipeline serves as the central routing engine for PDX (Portable Digital Xray) biodata submissions, dynamically processing incoming form entries and intelligently distributing them to partner-specific databases. The system automatically detects submission sources through IP code identifiers and routes data to the appropriate destination databases for IHVN, APIN, ECEWS, CIHP, and CCFN - ensuring each healthcare partner receives their designated patient biodata while maintaining a centralized submission point.

The pipeline features robust error handling with comprehensive logging, including automatic fallback mechanisms for sheet detection and duplicate submission prevention. Each data routing event is meticulously tracked in a dedicated "Routing Log" with timestamps, destination details, and status monitoring, providing full audit trail capabilities. The system gracefully handles both real-time form submissions and manual data entries, making it suitable for both automated workflows and administrative data management scenarios.
