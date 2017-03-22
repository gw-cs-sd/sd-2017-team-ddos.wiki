Milestones:
* ~Track TCP and UDP flows~
* ~TCP replay~
* add naive LB - *need to finish debugging*
    * ~add a SELECTING_BACKEND state to the main state machine~
    * ~allow SELECTING_BACKEND to queue up packets from the client~
* pluggable LBs - *allow the load balancer to be specified on the command line*
    * round robin
    * least connections
    * smart queue time algorithm
