# UNDER CONSTRUCTION

## The Short Way
1. checkout bearded-avenger/master
1. checkout bearded-avenger-deploymentkit under bearded-avenger/deploymentkit
1. test sqlite && es 
    * `bash helpers/test_ubuntu16.sh`
    * `bash helpers/test_ubuntu16_es.sh`
1. if everything checks out OK, tag the release
1. checkout deploymentkit
1. tweak `cif_version` in `deploymentkit/global_vars.yml` to `the new version (eg: 3.0.X)`
1. merge the changes
1. tag bearded-avenger-deploymentkit release

# The Long Way
1. link cif-ansible-role: `ln -sf ../cif-ansible-role deploymentkit/roles/csirtgadgets.cif`
1. test sqlite && es 
    * `bash helpers/test_ubuntu16.sh`
    * `bash helpers/test_ubuntu16_es.sh`
1. merge master
1. tweak `cif_version` in `deploymentkit/global_vars.yml` to `master`
1. test `helpers/test_ubuntu_blank.sh`
1. tag bearded-avenger release
1. set new release version in `cif-ansible-role/defaults/main.yml`
1. adjust tag and push cif-ansible-role tags (import too in galaxy)
1. remove deploymentkit/roles/csirtgadgets.cif
1. adjust deploymentkit/ansible.sh csirtgadgets.cif version
1. test checkout of deploymentkit master on blank
1. reboot
1. tag deploymentkit
