### Read last specified lines of Liferay logs
```groovy
import java.io.File
import java.util.LinkedList

File file = new File("logs/liferay.2026-02-10.log")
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