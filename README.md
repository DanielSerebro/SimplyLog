# Simply Log: Remote Console for Unity

![Simply Log Dashboard](Screenshot.png)

Simply Log is a high-performance, portable Node.js application designed as a lightweight, self-hosted alternative for monitoring logs and exceptions from your remote Unity instances. Get real-time feedback from your mobile, VR, PC, or console builds with ease!

## 💎 Simply Log Pro

Need more power? Unlock unlimited log capacity with Simply Log Pro.

[Buy Simply Log Pro License](https://danthedev.lemonsqueezy.com/)

*License keys can be entered within the settings menu inside the application.*

### Free vs. Pro Version Comparison

| Feature | Free Version | Pro Version |
| :--- | :--- | :--- |
| **Max Log Capacity** | 1,000 logs (circular buffer) | **Unlimited** |

*In the free version, once the 1,000 log limit is reached, the earliest log is removed to make space for new entries.*

## ✨ Features

*   **Unity-First Development:** Tailored for Unity's ecosystem. High performance, quick integration, and one-time configuration setups.
*   **Comprehensive Log Capture:** Captures and displays all Log, Warning, Error, and Exception types.
*   **Cross-Device Compatibility:** Send logs from any device running Unity or a Unity executable, perfect for hard-to-debug platforms like VR headsets, game consoles, and the Steam Deck.
*   **Configurable Settings:** Easily adjust the server port and define the maximum number of logs to capture via a simple `config.txt` file or directly from the web UI.
*   **Totally Self-Hostable:** Maintain complete control over your data by hosting Simply Log on your own server.
*   **Funnels Ready:** Works seamlessly with tools like Tailscale Funnels for secure remote access and monitoring.
*   **Local Log Ingestion:** Drag and drop your `Player.log`, `.txt`, or any other text files directly into the dashboard to ingest and analyze past logs.

## 🚀 Quick Start Guide

Getting Simply Log up and running is straightforward!

### 1. Download and Run the Server

1.  **Download:** Grab the latest release for your operating system (Windows/Linux) from the [GitHub Releases page](https://github.com/DanielSerebro/SimplyLog/releases/tag/Release).
2.  **Extract:** Unzip the downloaded archive to a location of your choice.
3.  **Run:**
    *   **Windows:** Double-click `simplylog-win.exe`.
    *   **Linux:** Execute `./simplylog-linux` from your terminal.
    *   *(Alternatively, if you have Node.js installed, you can clone this repository and run `node server.js`.)*
4.  **Access Dashboard:** Open your web browser and navigate to `http://localhost:3000` (or the port specified in `config.txt`).

### 2. Integrate with Unity

Simply add the provided `SimplyLogClient.cs` script to any persistent GameObject in your Unity project.

1.  Create an empty GameObject in your first scene (e.g., named "SimplyLogManager").
2.  Attach the `SimplyLogClient.cs` script to this GameObject.
3.  **Configure:** In the Inspector, adjust the `Server Url` to point to your Simply Log server. If running on the same machine, `http://localhost:3000/ingest` is fine. If on a different machine or device, use its IP address (e.g., `http://192.168.1.100:3000/ingest`).

#### SimplyLogClient.cs (Included in your project)

```csharp
using UnityEngine;
using UnityEngine.Networking;
using System.Collections;
using System.Collections.Generic;
using System.Collections.Concurrent;
using System.Text;
using System.Threading;

public class SimplyLogClient : MonoBehaviour
{
    public string serverUrl = "http://localhost:3000/ingest";
    public float flushInterval = 1.0f;
    public int maxQueueSize = 5000;
    public int maxBatchSize = 100;

    private readonly ConcurrentQueue<LogEntry> queue = new ConcurrentQueue<LogEntry>();
    private int queueSize;

    private readonly List<LogEntry> batch = new List<LogEntry>(128);
    private readonly StringBuilder sb = new StringBuilder(4096);

    private WaitForSeconds wait;
    private bool isPosting;

    [System.Serializable]
    public class LogEntry
    {
        public string message;
        public string stackTrace;
        public string type;
        public string device;
    }

    void Awake()
    {
        wait = new WaitForSeconds(flushInterval);
        Application.logMessageReceivedThreaded += HandleLogThreaded;
        StartCoroutine(FlushLoop());
    }

    void OnDestroy()
    {
        Application.logMessageReceivedThreaded -= HandleLogThreaded;
    }

    private void HandleLogThreaded(string message, string stackTrace, LogType type)
    {
        if (Interlocked.CompareExchange(ref queueSize, 0, 0) >= maxQueueSize)
            return;

        var entry = new LogEntry
        {
            message = message,
            stackTrace = stackTrace,
            type = type.ToString(),
            device = SystemInfo.deviceName
        };

        queue.Enqueue(entry);
        Interlocked.Increment(ref queueSize);
    }

    private IEnumerator FlushLoop()
    {
        while (true)
        {
            yield return wait;

            if (isPosting)
                continue;

            if (queue.IsEmpty)
                continue;

            DrainQueue();

            if (batch.Count > 0)
            {
                string json = BuildJson(batch);
                StartCoroutine(Post(json));
            }
        }
    }

    private void DrainQueue()
    {
        batch.Clear();

        int count = 0;

        while (count < maxBatchSize && queue.TryDequeue(out var entry))
        {
            batch.Add(entry);
            Interlocked.Decrement(ref queueSize);
            count++;
        }
    }

    private string BuildJson(List<LogEntry> entries)
    {
        sb.Clear();
        sb.Append('[');

        for (int i = 0; i < entries.Count; i++)
        {
            if (i > 0)
                sb.Append(',');

            sb.Append(JsonUtility.ToJson(entries[i]));
        }

        sb.Append(']');
        return sb.ToString();
    }

    private IEnumerator Post(string json)
    {
        isPosting = true;

        using (var req = new UnityWebRequest(serverUrl, "POST"))
        {
            byte[] body = Encoding.UTF8.GetBytes(json);

            req.uploadHandler = new UploadHandlerRaw(body);
            req.downloadHandler = new DownloadHandlerBuffer();
            req.SetRequestHeader("Content-Type", "application/json");

            yield return req.SendWebRequest();

            if (req.result != UnityWebRequest.Result.Success)
            {
                Debug.LogWarning($"Log upload failed: {req.error}");

                yield return new WaitForSeconds(2f);

                foreach (var entry in batch)
                {
                    if (Interlocked.CompareExchange(ref queueSize, 0, 0) < maxQueueSize)
                    {
                        queue.Enqueue(entry);
                        Interlocked.Increment(ref queueSize);
                    }
                }
            }
        }

        isPosting = false;
    }
}
```

### 3. Start Monitoring!

Run your Unity game (in editor or as a build) and watch your logs appear in real-time on the Simply Log dashboard!
