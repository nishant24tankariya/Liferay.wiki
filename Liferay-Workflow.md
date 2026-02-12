## Assign workflow task to user

```groovy
import com.liferay.portal.kernel.util.PortalUtil
import com.liferay.portal.kernel.security.permission.PermissionCheckerFactoryUtil
import com.liferay.portal.kernel.security.permission.PermissionThreadLocal
import com.liferay.portal.kernel.service.UserLocalServiceUtil
import com.liferay.portal.kernel.workflow.WorkflowTaskManagerUtil
import com.liferay.portal.kernel.workflow.WorkflowInstanceManagerUtil

def currentUserId = 123456
def workflowtaskId = 123456
def assigneeUserId = 123456

def permissionChecker = PermissionCheckerFactoryUtil.create(UserLocalServiceUtil.getUser(currentUserId))
PermissionThreadLocal.setPermissionChecker(permissionChecker)
def workflowTask = WorkflowTaskManagerUtil.getWorkflowTask(PortalUtil.getDefaultCompanyId(), workflowtaskId)
def workflowInstance = WorkflowInstanceManagerUtil.getWorkflowInstance(PortalUtil.getDefaultCompanyId(), workflowTask.getWorkflowInstanceId())
WorkflowTaskManagerUtil.assignWorkflowTaskToUser(PortalUtil.getDefaultCompanyId(), currentUserId, workflowtaskId, assigneeUserId, null, null, workflowInstance.getWorkflowContext())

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