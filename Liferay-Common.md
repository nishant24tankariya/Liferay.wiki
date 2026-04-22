### Read last specified lines of Liferay logs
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