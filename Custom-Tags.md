## JSP page
* http does have to be a real address
```
<%@taglib prefix="pw" uri="http://stevesokasits.com/tags"%>
<html>
<body>
<h2><pw:Hello/></h2>
</body>
</html>
```
## JAR info
* Need to extend SimpleTag Support
* Use Intellij to override the method
```
package com.stevesokasits.customtags;

import javax.servlet.jsp.JspException;
import javax.servlet.jsp.JspWriter;
import javax.servlet.jsp.tagext.SimpleTagSupport;
import java.io.IOException;
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

public class CountDownTag extends SimpleTagSupport {

    @Override
    public void doTag() throws JspException, IOException {
        super.doTag();
        JspWriter out = getJspContext().getOut();

        LocalDate currentDate = LocalDate.now();

        LocalDate futureDate = LocalDate.parse("2018-11-21");

        int daysUntil = (int) ChronoUnit.DAYS.between(LocalDate.now(), futureDate);

        out.println(daysUntil + " days until oncall support starts");
    }
}
```
### META-INF/Custom.tld
* <tag> Is where you put the <name> for the JSP page

```
<taglib>
    <tlib-version>1.0</tlib-version>
    <jsp-version>2.0</jsp-version>
    <short-name>Tab Lib Demo</short-name>
    <!-- uri can be whatever you choose. it does not have to point to a real url
        the uri will be used  in the jsps that use the tab lib -->
    <uri>http://stevesokasits.com/tags</uri>

    <tag>
         <!-- name defines the tag that will be used in jsps to call your tage code -->
         <name>CountDown</name>
         <!-- tag class is th fully qualifed class containing the doTag()
              method tha tshoudl run when <Hello> is used -->
         <tag-class>com.stevesokasits.customtags.CountDownTag</tag-class>
         <!-- body content is used to pass values to your tag code -->
         <body-content>empty</body-content>
    </tag>
</taglib>
```


