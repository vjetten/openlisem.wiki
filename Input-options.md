The number of input maps needed for a OpenLISEM run depends on the selected options. Most of these
options can be set from the user interface. Configuration of a OpenLISEM model run can be saved and loaded
in a .run file. This is an easy to edit ASCII file containing a line for every option, with the option name and
its value. Default values are used to fill up any missing data in a .run file. The options can also be used as
command line arguments when OpenLISEM is used without user interface. For more information about this,
see the section about running OpenLISEM.

Besides options about functionality, many options about technical parts of the model are available to
users. Minimum time steps, courant factors and approximation methods are some of these options. In
general, when not sure about the influence of an option on the model, it is best to use the default value
for that option. The default values have been chosen in such a way that they should ensure optimal
performance in a wide range of problems. Changing these values to outside their proper range can
generate errors within the model, and lead to unrealistic behavior.