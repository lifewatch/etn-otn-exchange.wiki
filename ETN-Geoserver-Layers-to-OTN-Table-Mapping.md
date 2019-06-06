## Mapping for ETN's Deployment Geoserver Layer
The below table shows the columns in OTN's deployment tables with an example and shows the equivalent column in ETN's Deployment Geoserver layer.

Column   in OTN | Example row in OTN | Column in ETN
-- | -- | --
otn_array | SAMPLE | projectcode
station_no | SMP123 | station_name
deploy_date_time | 2019-01-01 12:34:56 | deploy_date_time
deploy_lat | 44.63 | deploy_lat
deploy_long | -63.58 | deploy_long
bottom_depth | 12 | bottom_depth
riser_length | 34 | riser_length
instrument_depth | 56 | instrument_depth
ins_model_no | VR2W | split_part(receiver, '-', 1)
ins_serial_no | 123456 | split_part(receiver, '-', 2)
transmitter | null/A69-1303-12345 |  transmitter
transmit_model | null | model
ar_model_no | PORT MFE |  ar_model_number
ar_serial_no | 12345 |  ar_serial_number
deployed_by | Jane Doe |  receiver_deployed_by
recovered | y |  recovered
recover_date_time | 2019-10-10 12:34:56 | recover_date_time
recover_lat | 44.65 | recover_lat
recover_long | -63.56 | recover_long
data_downloaded | y |  data_downloaded
download_date_time | 2019-10-10 12:34:56 | download_date_time
filename | vr2w_12345_sample.vrl | filename
comments | Sample data | comments

## Mapping for ETN's Active_deployment_network Geoserver Layer
The below table shows the columns in OTN's stations table with an example  and shows the equivalent column in ETN's active_deployment_network Geoserver layer.


Column in OTN | Example row in OTN | Column in ETN
-- | -- | --
station_name | SMP123 | station_name
otn_array | SAMPLE | collectioncode
station_no | SMP123 | station_name
locality | Dalhousie University | locality
date | 2019-01-01 12:34 | deploy_date
next_proposal_date | null | null
proposal_number | null | null
otn_mission_id | SPL123 | null
intended_lat | 44.65 | stn_lat
intended_long | -63.58 | stn_long
depth_m | 123 |  depth_m
notes | Sample data | null
stationstatus | active | stationstatus