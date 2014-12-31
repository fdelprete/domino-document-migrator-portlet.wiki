Il pulsante "Start the import task" della pagina view.jsp è un button così definito:

> 					<aui:button-row>
> 						<liferay-portlet:actionURL var="taskURL">
> 							<portlet:param name="<%=ActionRequest.ACTION_NAME%>"
> 								value="startTask" />
> 							<portlet:param name="redirect" value="<%=currentURL%>" />
> 						</liferay-portlet:actionURL>

> 						<%
> 							String taglibTask = "submitForm(document."
> 															+ renderResponse.getNamespace()
> 															+ "fm, '" + taskURL + "');";
> 						%>
> 						<c:if test="<%=!isConfigValid%>">
> 							<div class="alert alert-info">
> 								<liferay-ui:message
> 									key="please-validate-and-save-the-config-before-starting-tha-background-task" />
> 							</div>
> 						</c:if>
> 						<aui:button onClick="<%=taglibTask%>" value="start-task"
> 							disabled="<%=!isConfigValid%>" />
> 					</aui:button-row>

Se la configurazione non è stata validata il button rimane disabled, altrimenti verrà eseguita [l'azione **startTask**](L'azione startTask) definita nella actionURL della portlet class  [com.fmdp.domino_migrator.portlet.DominoDocMigPortlet](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/docroot/WEB-INF/src/com/fmdp/domino_migrator/portlet/DominoDocMigPortlet.java)

