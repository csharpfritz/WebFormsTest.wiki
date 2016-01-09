WebFormsTest is in very early stages, and there are some limitations that prevent complete testing of an average web forms project:

*  No support for App_Code folder contents

*  No support for testing user controls (ASCX.cs files)
   * These controls will be instantiated and added to the tree, but you cannot directly test them... yet