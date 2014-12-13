# Deployment

To deploy, the system takes the global [[configuration]] and a description of
the particular machine,

```
# Run node-1, index-11 and index-21 here
<#node-1> a :NodeServer ;
    :name       "Node-1" ;
    :port       4011 ; 
    :data     	"N1" ;
    .

# Index-1
<#index-11>  a  :IndexServer ;
    :name       "Index-11" ;
    :port       4012 ; 
    :data     	"I11" ;
    .

# Index-2
<#index-21>  a  :IndexServer ;
    :name       "Index-21" ;
    :port       4016 ; 
    :data     	"I21" ;
     .
```
