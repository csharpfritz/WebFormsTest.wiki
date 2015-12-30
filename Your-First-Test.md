Your first test will inspect that a property on a page has been set properly during the Load event.  With a web form code-behind that looks like the following:

    public class _Default : TestablePage {

      public _Default() {

        Load += Page_Load;

      }

      protected void Page_Load(object sender, EventArgs args) {

        LoadEventTriggered = true;

      }

      public bool LoadEventTriggered = false;

    }

