Il pulsante "Validate and save" è il button di tipo submit della form della pagina view.jsp

> 			<aui:button-row>
> 				<aui:button type="submit" value="validate-and-save" />
> 			</aui:button-row>

E' associato a questo actionUrl

> 		<portlet:actionURL var="dominoDocMigURL">
> 			<portlet:param name="<%=ActionRequest.ACTION_NAME%>"
> 				value="saveDominoConfig" />
> 		</portlet:actionURL>

Il file portlet.xml definisce la portlet class [com.fmdp.domino_migrator.portlet.DominoDocMigPortlet](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/docroot/WEB-INF/src/com/fmdp/domino_migrator/portlet/DominoDocMigPortlet.java)

> 		<portlet-class>com.fmdp.domino_migrator.portlet.DominoDocMigPortlet</portlet-class>

in cui troviamo la nostra 

> 	public void saveDominoConfig(javax.portlet.ActionRequest actionRequest,
> 			javax.portlet.ActionResponse actionResponse)
> 			throws PortletException, IOException, Exception {

Qui vengono validati i parametri di configurazione tramite la

>              validateDominoParameters(actionRequest);

e poi vengono salvati nelle portlet preferences.