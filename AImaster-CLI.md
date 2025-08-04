# **AImaster CLI – Local AI Assistant for Console and Serial Devices**

**AImaster CLI** is a cross‑platform command‑line tool for interacting with a locally running [Ollama](https://ollama.com/) LLM server.  
It works in two modes:  
- **Console mode** – Runs directly in your terminal with streaming responses.  
- **Serial mode** – Streams AI responses to a connected serial device (e.g., embedded systems, retro computers).  

The CLI supports single‑shot prompts, multi‑turn conversations, and file‑based context injection, making it ideal for both quick queries and complex, context‑aware tasks.

---

## **How It Works**
1. **Local Ollama Server**  
   - The CLI connects to an Ollama API endpoint (default: `http://localhost:11434/api/chat`) running any supported model.  
   - You can configure the model and API URL in `config.txt`.

2. **Two Output Modes**  
   - **Serial Mode**: If a configured serial port is available, output is streamed directly to the connected device.  
   - **Console Mode**: If no serial port is detected, output streams to the terminal and is also logged to `log.txt`.

3. **Streaming Interaction**  
   - Uses HTTP streaming via `libcurl` to receive model responses in real time.  
   - Supports multi‑turn chat with full context retention between messages.

4. **Commands**  
   - `ASK <question>` – Ask a one‑off question.  
   - `INT` – Enter interactive conversation mode until `/bye`.  
   - `READ` – Send a file and context to the model for absorption.  
   - `RESET` – Clear chat history.  
   - `WHO` – Show current configuration.  
   - `HELP` – List available commands.  
   - `DIAG` – Toggle diagnostic output of raw JSON chunks.  

5. **Code Block Extraction**  
   - Any triple‑backtick fenced code in the model’s response is automatically saved to the `code/` directory with a timestamp.  
   - The first line of each saved code block is prefixed with `# ` for easy identification.

6. **Configurable at Runtime**  
   - `config.txt` defines the serial port, baud rate, Ollama URL, and model.  
   - `cmds.txt` defines custom help descriptions for commands.

---

## **Example Workflow**
````
$ bash
$ ./ollama_cli
Ollama CLI`
Type HELP for a list of commands.

> INT
[Interactive mode] Type your messages. Type /bye to exit.
-> Hello
[Thinking..]
Hello there! How can I help you today?
-> Give me Python code to print numbers 1-10
[Thinking..]
python
for i in range(1, 11):
     print(i)
[Saved code block to code/20250804_170158.txt]
/bye
[Returning to main prompt]
>
 
