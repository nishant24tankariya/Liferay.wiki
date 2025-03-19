## Delete all object entries from specific object definition

```groovy
import com.liferay.object.service.ObjectDefinitionLocalServiceUtil
import com.liferay.object.service.ObjectEntryLocalServiceUtil

def companyId = 90164389182302L
def groupId = 1595990
def objectDefinitionERC = "EVENT_REGISTRATION"

def eventRegistrationObjectDefinition = ObjectDefinitionLocalServiceUtil
		.getObjectDefinitionByExternalReferenceCode(, companyId)

def objectEntries = ObjectEntryLocalServiceUtil.getObjectEntries(
		groupId, eventRegistrationObjectDefinition.getObjectDefinitionId(), -1, -1)

for (def objectEntry : objectEntries) {
	ObjectEntryLocalServiceUtil.deleteObjectEntry(objectEntry)
}
```