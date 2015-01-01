## Scope

A project on migration of a portal built with XPages  (a technology of IBM Lotus Domino) to a portal based on Liferay .

## Requirements

The documents managed on the Lotus Domino platform must be migrated to Liferay .

They must be imported in the standard Liferay library Documents And Media: a number of documents of various types ( pdf , office files , images, videos , etc. ) stored within a Lotus Notes database .

The documents are very numerous, and some also contain metadata that you want to keep ( descriptions, titles, tags, categories, etc.).

## Proposed Solution

Given the amount of documents to be imported, it was decided to adopt an asynchronous procedure .

In the latest version of Liferay 6.2 you have available the new framework of the BackgroundTask built on the strong foundation of the Liferay Enterprise Message Bus. Compared to other solutions (Quartz scheduler , messages on the ESB ) that provides a possibility to monitor the progress of the running tasks and, in general, a better control on the background task.

We will develop a portlet on the control panel that allows the configuration of the import task, the launch of the same task, its performance and its monitoring.

## Main steps

1. We define the configuration parameters for the import task (access parameters to the Domino server, Notes database, view that selects the documents to be imported, the Notes Rich Text field containing attachments that you have to import, etc. ) .

1. Then you create a BackgroundTask passing parameters to be used by the import process and the class that implements the code import.

1. The _execute_ method of [NotesAttachmentTaskExecutor.class](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/docroot/WEB-INF/src/com/fmdp/bulk/domino/NotesAttachmentTaskExecutor.java) contains the code that will run the import documents process.

1. For each imported document some counters inside a special bean are updated. The bean is then sent as a message to the BACKGROUND_TASK_STATUS destination.

1. This way you can monitor the progress of the task of importing showing it on the user interface .