# Objectives
* Create a basic action: Add a rule to whenever a file is added to a folder, it sets the SC web flag to **true**.
* Add the move replaced action: There's 3 folders: _draft, active_ and _archived_. When file 1 (in _draft_), associated to file 2 (in _active_), is moved to _active_, automatically move file 2 to _archived_.
* Create custom behaviours associated to a content type

# Creating an action configurable in Alfresco Share
The `someco-action.js` should be located in `alfresco-share-jar/src/main/resources/META-INF/resources/alfresco-share-jar/js/someco/widgets/someco-action.js`

# Figuring out which policies to bind (Javadoc)
To find out what's available, check out the [Javadoc](http://dev.alfresco.com/resource/docs/java/overview-summary.html). 
For example, if you want to check policies in detail:
* [ContentServicePolicies](http://dev.alfresco.com/resource/docs/java/org/alfresco/repo/content/ContentServicePolicies.html)
* [CopyServicePolicies](http://dev.alfresco.com/resource/docs/java/org/alfresco/repo/copy/CopyServicePolicies.html)
* [NodeServicePolicies](http://dev.alfresco.com/resource/docs/java/org/alfresco/repo/node/NodeServicePolicies.html)
* [VersionServicePolicies](http://dev.alfresco.com/resource/docs/java/org/alfresco/repo/version/VersionServicePolicies.html)
* [CheckOutCheckInServicePolicies](http://dev.alfresco.com/resource/docs/java/org/alfresco/repo/coci/CheckOutCheckInServicePolicies.html)
