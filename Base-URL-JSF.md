Skrip BASE URL pada Template JSF 


&lt;base href="#{request.requestURL.substring(0, request.requestURL.length() - request.requestURI.length())}#{request.contextPath}/" /&gt;

<b:navLink value="Propinsi" 
        href="wilayah/propinsi.jsf"></b:navLink>
<b:navLink value="Anggaran" 
        href="anggaran/form.jsf"></b:navLink>

     
