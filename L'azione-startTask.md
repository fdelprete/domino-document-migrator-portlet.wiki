Tale azione è definita nella portlet class  [com.fmdp.domino_migrator.portlet.DominoDocMigPortlet](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/docroot/WEB-INF/src/com/fmdp/domino_migrator/portlet/DominoDocMigPortlet.java)

> 	public void startTask(javax.portlet.ActionRequest actionRequest,
> 			javax.portlet.ActionResponse actionResponse)
> 			throws PortletException, IOException 

Qui vengono lette le preferences memorizzate dalla validazione 

>		PortletPreferences preferences = actionRequest.getPreferences();
>		String dominoHostName = preferences.getValue("dominoHostName", StringPool.BLANK);
>		...

e vengono memorizzate nella mappa di configurazione che userà il BackgroundTask

> 		Map<String, Serializable> taskContextMap = new HashMap<String, Serializable>();
> 		taskContextMap.put("dominoHostName", dominoHostName);
> 		...

Vengono valorizzate anche le altre variabili necessarie al BackgroundTask che infine viene invocato:

>         	BackgroundTask backgroundTask = BackgroundTaskLocalServiceUtil.addBackgroundTask(themeDisplay.getUserId(), themeDisplay.getSiteGroupId(), 
> 					StringPool.BLANK, servletContextNames, NotesAttachmentTaskExecutor.class, 
> 					taskContextMap, serviceContext);
>         	actionRequest.setAttribute("backgroundTaskId", backgroundTask.getBackgroundTaskId());

Si noti che uno degli argomenti di addBackgroundTask è la classe [NotesAttachmentTaskExecutor.class](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/docroot/WEB-INF/src/com/fmdp/bulk/domino/NotesAttachmentTaskExecutor.java) che implementa il TaskExecutor (qui c'è la logica di business). 
Se il comando addBackgroundTask va a buon fine, il task viene eseguito immediatamente (questo potrebbe essere un limite).

Una volta lanciato il task memorizzo nella sessione della portlet il "backgroundTaskId": sarà utile per monitorare l'esecuzione del task.