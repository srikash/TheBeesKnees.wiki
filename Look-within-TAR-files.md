# Look two depth-levels into a tar-gz file
`tar --exclude="*/*/*" -tf sub-01_dicoms.tar.gz`

# only extract folder of interest
`tar -xvf sub-01_dicoms.tar.gz sub-01/001-AALScout`