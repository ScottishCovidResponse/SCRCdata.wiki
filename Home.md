For reference, the data repository is located here:
`https://data.scrc.uk`

Example source data and data product files uploaded to Boydorr server here:  
`../../srv/ftp/scrc/human/infection/SARS-CoV-2/scotland/mortality/20200716.0.csv`  
`../../srv/ftp/scrc/human/infection/SARS-CoV-2/scotland/mortality/20200716.0.h5`  


Things that need done:

* Download conversion tables from here https://github.com/JabRef/abbrv.jabref.org/blob/master/journals/journal_abbreviations_lifescience.csv
* Fix arxiv query
* Upload litcovid/medarxiv/bioarxiv/arxiv metadata to the data repository
* Add assertthat::assert_that() check to post_data() to check if length(uri_output) == 1
* Make upload paper template
* Make upload parameter with paper as a source template
* Change Dimension_*_title from length 1 vector to string
* Fix Shiny App
* Figure out which component in scotgov_management needed an issue attached to it
* Make template for uploading a dataset with multiple sources]
* Make spatial conversion table
* Make age conversion table
* Make script to push csv and h5 files to FTP
* Make script to push tool files to repo
* Fix SCRCdataAPI CI
* Fix DStore git problem
* Add unit tests and assertthat statements