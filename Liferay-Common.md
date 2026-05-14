## Read last specified lines of Liferay logs
```groovy
import java.io.File
import java.time.format.DateTimeFormatter
import java.time.LocalDateTime
import java.util.LinkedList

String today = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd"))

File file = new File("logs/liferay.${today}.log")
int linesToRead = 1000

LinkedList<String> buffer = new LinkedList<>()

file.eachLine { String line ->
    buffer.add(line)
    if (buffer.size() > linesToRead) {
        buffer.removeFirst()
    }
}

buffer.each { String line ->
    println line
}
```


## Using Liferay predicate in groovy script
```groovy
import com.liferay.object.constants.ObjectDefinitionConstants
import com.liferay.object.rest.filter.factory.FilterFactory
import com.liferay.petra.sql.dsl.expression.Predicate
import com.liferay.portal.kernel.module.util.SystemBundleUtil

import org.osgi.framework.FrameworkUtil
import org.osgi.util.tracker.ServiceTracker

String filterString = "(filter.factory.key=" + ObjectDefinitionConstants.STORAGE_TYPE_DEFAULT + ")"

def osgiFilter = FrameworkUtil.createFilter(filterString)

def tracker = new ServiceTracker<>(SystemBundleUtil.getBundleContext(), osgiFilter, null)
tracker.open()

FilterFactory<Predicate> filterFactory = tracker.getService()

def objectDefinition = // Get object definition here...

Predicate predicate = filterFactory.create("roleName eq 'test'", objectDefinition)

tracker.close()
```


## Make private page to public
```groovy
import com.liferay.portal.kernel.model.Group
import com.liferay.portal.kernel.model.Layout
import com.liferay.portal.kernel.model.LayoutConstants
import com.liferay.portal.kernel.model.LayoutFriendlyURL
import com.liferay.portal.kernel.service.GroupLocalServiceUtil
import com.liferay.portal.kernel.service.LayoutLocalServiceUtil
import com.liferay.portal.kernel.service.LayoutFriendlyURLLocalServiceUtil
import com.liferay.portal.kernel.service.ServiceContext

long TARGET_GROUP_ID = 0L
boolean DRY_RUN = true

def log = { String msg -> out.println("[${new Date().format('HH:mm:ss')}] ${msg}") }

def updateFriendlyURLs = { Layout layout ->
    List<LayoutFriendlyURL> friendlyURLs = LayoutFriendlyURLLocalServiceUtil.getLayoutFriendlyURLs(layout.getPlid())

    friendlyURLs.each { LayoutFriendlyURL friendlyURL ->
        friendlyURL.setPrivateLayout(false)
        LayoutFriendlyURLLocalServiceUtil.updateLayoutFriendlyURL(friendlyURL)
    }

    log("    [FRIENDLY-URL] Updated ${friendlyURLs.size()} friendly URL record(s) for plid=${layout.getPlid()}")
}

def convertPrivateToPublic = { long groupId ->
    List<Layout> privateLayouts = LayoutLocalServiceUtil.getLayouts(groupId, true)

    if (!privateLayouts) {
        log("  → No private pages found for groupId=${groupId}")
        return 0
    }

    log("  → Found ${privateLayouts.size()} private page(s) for groupId=${groupId}")

    int converted = 0

    privateLayouts.each { Layout layout ->
        try {
            String pageInfo = "  Page: [layoutId=${layout.getLayoutId()}, " +
                              "plid=${layout.getPlid()}, " +
                              "friendlyURL=${layout.getFriendlyURL()}, " +
                              "name=${layout.getName(Locale.ENGLISH)}]"

            if (DRY_RUN) {
                log("  [DRY-RUN] Would convert${pageInfo}")
            } else {
                layout.setPrivateLayout(false)
                LayoutLocalServiceUtil.updateLayout(layout)
                updateFriendlyURLs(layout)

                Layout draftLayout = LayoutLocalServiceUtil.fetchDraftLayout(layout.getPlid())

                if (draftLayout != null) {
                    draftLayout.setPrivateLayout(false)
                    LayoutLocalServiceUtil.updateLayout(draftLayout)
                    updateFriendlyURLs(draftLayout)

                    log("  [CONVERTED DRAFT]  Page: [layoutId=${draftLayout.getLayoutId()}, " +
                        "plid=${draftLayout.getPlid()}, " +
                        "friendlyURL=${draftLayout.getFriendlyURL()}]")
                }

                log("  [CONVERTED]${pageInfo}")
                converted++
            }
        } catch (Exception e) {
            log("  [ERROR] Failed to convert layoutId=${layout.getLayoutId()}: ${e.getMessage()}")
        }
    }

    return converted
}

log("Processing groupId=${TARGET_GROUP_ID}...")
int totalConverted = convertPrivateToPublic(TARGET_GROUP_ID)

if (DRY_RUN) {
    log("DRY-RUN complete. No changes were made.")
} else {
    log("Done. Total pages converted: ${totalConverted}")
}
```