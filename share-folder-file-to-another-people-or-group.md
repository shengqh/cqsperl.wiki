setfacl -m u:zhaos:rwx test_permission/

getfacl test_permission/

setfacl -R -m g:test_group:rwx test_permission/

getfacl test_permission/

