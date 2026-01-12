## Delete all object entries from specific object definition

```groovy
import com.liferay.object.service.ObjectDefinitionLocalServiceUtil
import com.liferay.object.service.ObjectEntryLocalServiceUtil

def companyId = 0
def groupId = 0
def objectDefinitionERC = ""

def eventRegistrationObjectDefinition = ObjectDefinitionLocalServiceUtil
	.getObjectDefinitionByExternalReferenceCode(objectDefinitionERC, companyId)

def objectEntries = ObjectEntryLocalServiceUtil.getObjectEntries(
	groupId, eventRegistrationObjectDefinition.getObjectDefinitionId(), -1, -1)

for (def objectEntry : objectEntries) {
	ObjectEntryLocalServiceUtil.deleteObjectEntry(objectEntry)
}
```

## Showing categories in Liferay object's detail page using information template

```freemarker
<#if (ObjectEntry_objectEntryId.getData())??>
  <#assign student=restClient.get("/c/students/${ObjectEntry_objectEntryId.getData()}?restrictFields=actions") />
  <#if student?has_content>
    <ul>
      <#list student.taxonomyCategoryBriefs as category>
        <li>${category.taxonomyCategoryName}</li>
      </#list>
    </ul>
  </#if>
</#if>
```

## Workflow Round Robin Script Assignment

```groovy
import com.liferay.portal.kernel.service.UserLocalServiceUtil
import com.liferay.portal.kernel.service.RoleLocalServiceUtil
import com.liferay.portal.kernel.model.role.RoleConstants
import com.liferay.petra.sql.dsl.DSLQueryFactoryUtil
import com.liferay.portal.workflow.kaleo.model.KaleoTaskAssignmentInstanceTable
import com.liferay.portal.workflow.kaleo.service.KaleoTaskAssignmentInstanceLocalServiceUtil

def ROLE_NAME = ""
def WORKFLOW_TRANSITION_NAME = ""

def role = RoleLocalServiceUtil.getRole(companyId, ROLE_NAME)

def roleUserIds = UserLocalServiceUtil.getRoleUserIds(role.getRoleId(), RoleConstants.TYPE_REGULAR)

def dslQuery = DSLQueryFactoryUtil.select()
	.from(KaleoTaskAssignmentInstanceTable.INSTANCE)
	.where(KaleoTaskAssignmentInstanceTable.INSTANCE.kaleoTaskName.eq(WORKFLOW_TRANSITION_NAME))
	.orderBy(KaleoTaskAssignmentInstanceTable.INSTANCE.createDate.descending())
	.limit(0, 1)

def assignmentRequests = KaleoTaskAssignmentInstanceLocalServiceUtil.dslQuery(dslQuery)

def userIdIndex = 0;

if (assignmentRequests != null && assignmentRequests.size() > 0) {
	def kaleoUserId = assignmentRequests.get(0).getCurrentAssigneeClassPK()

	def idx = roleUserIds.findIndexOf { it == kaleoUserId }

	if (idx != -1 && idx < roleUserIds.size() - 1) {
		userIdIndex = idx + 1
	}
}

userId = roleUserIds[userIdIndex]
```