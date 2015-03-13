(wiki page copied from previous google code hosting)

## summary software design

The following modules make up the complete SAMS system. Each module is compiled into a specific JAR library.

  * *fileutils* - Contains some utilities to work on files and directories.
    
  * *sig* - Defines the classes Signature and Signature.Datapoint.
    
  * *sigoper*  (depends on sig) - Defines the main interfaces to work with operations (IOperation, IBinarySignatureOperation, and ISingleSignatureOperation). Package sigoper.impl contains several implemented operations. Third-part library:
    * [http://beanshell.org/ BeanShell] is used for scripted operations.
    
  * *specfile*  (depends on sig) - Defines the ISpectrumFile interface. Package specfile.impl contains implementations for ASD and GER file formats.
    
  * *sfsys* - Defines a simple filesystem. This is used to structure SAMS databases and groupings.

  * *envifile*  (depends on sig) - To work with files in standard Envi format. Currently only the BIP interleave is supported.
    
  * *samscore* (depends on fileutils, sigoper, envifile, specfile, sfsys) - This is the core non-GUI module. Main components are the ISamsDb interface, the entry point Sams, and the class SamsDbManager to perform non-simple operations on a database.
    
  * *samsgui* (depends on samscore) - Contains the code for the graphical user interface to the SAMS system. An instantiation of the well-known Model-View-Controller (MVC) pattern is applied in its design. Third-part libraries:
    * http://ptolemy.eecs.berkeley.edu/java/ptplot/ is used as the plotting engine.
    * http://incors.org/ kunststoff used for the Look & feel.