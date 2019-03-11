Document processors are the heart of what JesterJ is about. Everything else in the system is meant to procure data and feed it to the document processors in an orderly fashion. JesterJ aims to provide useful document processors that when used in combination can serve most common use cases. When unique use cases arrive it should also be easy to create custom processors.

# Existing Processors

## Field Manuipulations
These processors massage data within a field, or move data among fields.
### CopyField
### DropFieldProcessor
### FieldTemplateProcessor
### RegexValueReplace
### SetReadableFileSize
### SimpleDateTimeReformatter
### SplitFieldProcessor
### UrlEncodeFieldProcessor
### SetStaticValue

## Data Enrichment
These processors acquire additional data to be added to the document.
### FetchUrl

## Data Extraction 
These processors analyze the raw data read by a scanner and use it to populate many document fields. They also may manipulate the cached copy of the data originally read by the processor.
### StaxExtractingProcessor
### TikaProcessor

## Data Flow
These processors relate to the flow of data through the ingestion DAG.
### LogAndDrop
### LogAndFail

## Solr Specific
These processors prepare or send data to Apache Solr
### PreAnalyzeFields
### SendToSolrCloudProcessor

## Abstract Base Classes
These classes may be useful in writing your own processors
### BatchProcessor
