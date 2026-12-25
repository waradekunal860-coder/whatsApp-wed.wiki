
<html>
<body>
<!--StartFragment--><div><div><div><div><div><div><div><div><div><div><div><p><span>I checked your uploaded </span><span><span><strong>Chatapp GitHub Wiki</strong></span></span><span>. Part 8 and Part 9 cover practical exercises and converting the basic WhatsApp-like chat application into a proper messaging application.</span></p><p><span>Your project uses:</span></p><ul><li><div><div><p><span><span><strong>Frontend:</strong></span></span><span> React + Vite</span></p></div></div></li><li><div><div><p><span><span><strong>Backend:</strong></span></span><span> Node.js + Express</span></p></div></div></li><li><div><div><p><span><span><strong>Real-time communication:</strong></span></span><span> Socket.IO</span></p></div></div></li><li><div><div><p><span><span><strong>Database:</strong></span></span><span> SQLite (new addition)</span></p></div></div></li><li><div><div><p><span><span><strong>Operating system:</strong></span></span><span> Linux (Ubuntu/Kali Linux)</span></p></div></div></li></ul><p><span>I will explain both parts with the exact file locations, complete code, Linux terminal commands, and testing instructions.</span></p><h1><span><strong>Part 8 – Practical exercises</strong></span></h1><p><span>The Wiki gives 8 exercises. We will implement them in your existing </span><code><span>MyWhatsApp</span></code><span> project.</span></p><h2><span><strong>8.1 Project folder structure</strong></span></h2><p><span>Your project should have this structure:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">MyWhatsApp/
│
├── server/
│   ├── server.js
│   └── package.json
│
└── client/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    ├── package.json
    └── vite.config.js</code></pre></div></div><p><span>Open the project in Linux:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp
code .</code></pre></div></div><h2><span><strong>8.2 Exercise 1 – Change application title</strong></span></h2><p><span><span><strong>File location:</strong></span></span></p><p><code><span>client/src/App.jsx</span></code></p><p><span>Find the heading and change it:</span></p><div><div><pre dir="ltr"><code data-language="javascript">&lt;h1&gt;MyWhatsApp Chat Application&lt;/h1&gt;</code></pre></div></div><p><span>Change the browser tab title in:</span></p><p><code><span>client/index.html</span></code></p><div><div><pre dir="ltr"><code data-language="html">&lt;title&gt;MyWhatsApp Chat Application&lt;/title&gt;</code></pre></div></div><h2><span><strong>8.3 Exercise 2 – Change background colour</strong></span></h2><p><span><span><strong>File location:</strong></span></span></p><p><code><span>client/src/App.css</span></code></p><p><span>Add:</span></p><div><div><pre dir="ltr"><code data-language="css">body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #e5ddd5;
}

.chat-container {
    max-width: 600px;
    margin: 30px auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
}</code></pre></div></div><h2><span><strong>8.4 Exercise 3 – Change username</strong></span></h2><p><span>In </span><code><span>client/src/App.jsx</span></code><span>, use React state:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const [username, setUsername] = useState("Student A");</code></pre></div></div><p><span>Display an editable username:</span></p><div><div><pre dir="ltr"><code data-language="javascript">&lt;input
    type="text"
    value={username}
    onChange={(e) =&gt; setUsername(e.target.value)}
    placeholder="Enter username"
/&gt;</code></pre></div></div><p><span>This allows the user to change their name.</span></p><h2><span><strong>8.5 Exercise 4 – Add message counter</strong></span></h2><p><span>Inside the </span><code><span>App</span></code><span> component:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const [messages, setMessages] = useState([]);</code></pre></div></div><p><span>Display the message count:</span></p><div><div><pre dir="ltr"><code data-language="javascript">&lt;h3&gt;Total Messages: {messages.length}&lt;/h3&gt;</code></pre></div></div><p><span>When a new message arrives, update the messages array using </span><code><span>setMessages</span></code><span>.</span></p><h2><span><strong>8.6 Exercise 5 – Display date and time</strong></span></h2><p><span>When sending a message, include the current date and time:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const messageData = {
    username: username,
    message: message,
    time: new Date().toLocaleString()
};</code></pre></div></div><p><span>Display it:</span></p><div><div><pre dir="ltr"><code data-language="javascript">&lt;p&gt;{msg.username}: {msg.message}&lt;/p&gt;
&lt;small&gt;{msg.time}&lt;/small&gt;</code></pre></div></div><h2><span><strong>8.7 Exercise 6 – Test three browsers</strong></span></h2><ol><li><div><div><p><span>Start the backend.</span></p></div></div></li><li><div><div><p><span>Start the frontend.</span></p></div></div></li><li><div><div><p><span>Open Chrome.</span></p></div></div></li><li><div><div><p><span>Open Firefox.</span></p></div></div></li><li><div><div><p><span>Open Edge.</span></p></div></div></li><li><div><div><p><span>Enter different usernames.</span></p></div></div></li><li><div><div><p><span>Send messages from each browser.</span></p></div></div></li></ol><p><span>All three browsers should receive the messages in the original prototype.</span></p><h2><span><strong>8.8 Exercise 7 and 8 – User connect and disconnect messages</strong></span></h2><p><span><span><strong>File location:</strong></span></span> <code><span>server/server.js</span></code></p><p><span>Add these Socket.IO events inside your connection handler:</span></p><div><div><pre dir="ltr"><code data-language="javascript">io.on("connection", (socket) =&gt; {
    console.log("User connected:", socket.id);

    socket.broadcast.emit("user-status", {
        message: "A user joined the chat"
    });

    socket.on("disconnect", () =&gt; {
        console.log("User disconnected:", socket.id);

        io.emit("user-status", {
            message: "A user left the chat"
        });
    });
});</code></pre></div></div><p><span>In </span><code><span>client/src/App.jsx</span></code><span>, listen for the status:</span></p><div><div><pre dir="ltr"><code data-language="javascript">useEffect(() =&gt; {
    socket.on("user-status", (data) =&gt; {
        alert(data.message);
    });

    return () =&gt; {
        socket.off("user-status");
    };
}, []);</code></pre></div></div><p><span><span><strong>Important:</strong></span></span><span> Keep this code inside the existing </span><code><span>io.on("connection")</span></code><span> handler rather than creating a second server or Socket.IO instance.</span></p><h1><span><strong>Part 9 – Convert prototype into a proper messaging application</strong></span></h1><p><span>The Wiki describes six development stages. We will build them in order.</span></p><h2><span><strong>Stage 1 – Database integration (SQLite)</strong></span></h2><div>Implementation</div><p><span><span><strong>Objective:</strong></span></span><span> Save messages permanently. Even after restarting the server, old messages should remain available.</span></p><h3><span><strong>Step 1: Install SQLite packages</strong></span></h3><p><span>Open a new Linux terminal:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

npm install sqlite3</code></pre></div></div><p><span>Check installation:</span></p><div><div><pre dir="ltr"><code data-language="bash">npm list sqlite3</code></pre></div></div><h3><span><strong>Step 2: Create database folder</strong></span></h3><p><span>Run:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

mkdir -p database</code></pre></div></div><p><span>Create this file:</span></p><div><div><pre dir="ltr"><code data-language="bash">touch database/db.js</code></pre></div></div><p><span>Exact location:</span></p><p><code><span>MyWhatsApp/server/database/db.js</span></code></p><h3><span><strong>Step 3: Write database connection code</strong></span></h3><p><span>Paste this into </span><code><span>db.js</span></code><span>:</span></p><div><div><pre dir="ltr"><code data-language="javascript">
const sqlite3 = require("sqlite3").verbose();
const path = require("path");

const dbPath = path.join(__dirname, "chatapp.db");

const db = new sqlite3.Database(dbPath, (err) =&gt; {
    if (err) {
        console.error("Database connection failed:", err.message);
    } else {
        console.log("SQLite database connected");
    }
});

db.serialize(() =&gt; {
    db.run(`
        CREATE TABLE IF NOT EXISTS messages (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            sender_id INTEGER,
            receiver_id INTEGER,
            username TEXT NOT NULL,
            message TEXT NOT NULL,
            created_at DATETIME DEFAULT CURRENT_TIMESTAMP
        )
    `);
});

module.exports = db;
</code></pre></div></div><p><span>This creates a database named </span><code><span>chatapp.db</span></code><span> automatically.</span></p><h3><span><strong>Step 4: Update server.js</strong></span></h3><p><span><span><strong>File location:</strong></span></span> <code><span>MyWhatsApp/server/server.js</span></code></p><p><span>Replace the old code with this upgraded version:</span></p><div><div><pre dir="ltr"><code data-language="javascript">
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");
const cors = require("cors");
const db = require("./database/db");

const app = express();
const server = http.createServer(app);

app.use(cors({
    origin: "http://localhost:5173"
}));

app.use(express.json());

const io = new Server(server, {
    cors: {
        origin: "http://localhost:5173",
        methods: ["GET", "POST"]
    }
});

app.get("/", (req, res) =&gt; {
    res.send("MyWhatsApp Server is Running!");
});

// Get saved messages
app.get("/messages", (req, res) =&gt; {
    db.all(
        "SELECT * FROM messages ORDER BY id ASC",
        [],
        (err, rows) =&gt; {
            if (err) {
                return res.status(500).json({
                    error: err.message
                });
            }

            res.json(rows);
        }
    );
});

io.on("connection", (socket) =&gt; {
    console.log("User connected:", socket.id);

    socket.on("send_message", (data) =&gt; {
        if (
            !data ||
            typeof data.username !== "string" ||
            typeof data.text !== "string" ||
            !data.username.trim() ||
            !data.text.trim() ||
            data.username.length &gt; 50 ||
            data.text.length &gt; 2000
        ) {
            return;
        }

        const username = data.username.trim();
        const message = data.text.trim();

        db.run(
            `INSERT INTO messages (username, message)
             VALUES (?, ?)`,
            [username, message],
            function (err) {
                if (err) {
                    console.error("Save error:", err.message);
                    return;
                }

                const savedMessage = {
                    id: this.lastID,
                    username,
                    text: message
                };

                io.emit("receive_message", savedMessage);
            }
        );
    });

    socket.on("disconnect", () =&gt; {
        console.log("User disconnected:", socket.id);
    });
});

server.listen(3000, () =&gt; {
    console.log("Server running on port 3000");
});
</code></pre></div></div><p><span><span><strong>Important:</strong></span></span><span> This version still broadcasts messages to every connected browser. Private messaging will be implemented in Stage 3.</span></p><h3><span><strong>Step 5: Test database</strong></span></h3><p><span>Run:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

node server.js</code></pre></div></div><p><span>Expected output:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">SQLite database connected
Server running on port 3000</code></pre></div></div><p><span>Open another terminal:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

sqlite3 database/chatapp.db</code></pre></div></div><p><span>Inside SQLite:</span></p><div><div><pre dir="ltr"><code data-language="sql">.tables</code></pre></div></div><p><span>Expected:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">messages</code></pre></div></div><p><span>Check columns:</span></p><div><div><pre dir="ltr"><code data-language="sql">.schema messages</code></pre></div></div><p><span>Exit:</span></p><div><div><pre dir="ltr"><code data-language="sql">.quit</code></pre></div></div><div>Stage 1 completed</div><p><span>Your messages can now be saved permanently.</span></p><h2><span><strong>Stage 2 – User registration and login</strong></span></h2><div>Implementation</div><p><span><span><strong>Objective:</strong></span></span><span> Create individual accounts with secure password hashing and authentication.</span></p><h3><span><strong>Step 1: Install packages</strong></span></h3><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

npm install bcryptjs jsonwebtoken</code></pre></div></div><h3><span><strong>Step 2: Create authentication file</strong></span></h3><div><div><pre dir="ltr"><code data-language="bash">mkdir -p auth

touch auth/auth.js</code></pre></div></div><p><span>Exact location:</span></p><p><code><span>MyWhatsApp/server/auth/auth.js</span></code></p><h3><span><strong>Step 3: Create user table</strong></span></h3><p><span>Add this to </span><code><span>server/database/db.js</span></code><span>, inside the existing </span><code><span>db.serialize()</span></code><span> block:</span></p><div><div><pre dir="ltr"><code data-language="javascript">db.run(`
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        password TEXT NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
    )
`);</code></pre></div></div><h3><span><strong>Step 4: Create registration and login APIs</strong></span></h3><p><span>Add the following code to </span><code><span>server/auth/auth.js</span></code><span>:</span></p><div><div><pre dir="ltr"><code data-language="javascript">
const express = require("express");
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");
const db = require("../database/db");

const router = express.Router();

const SECRET = process.env.JWT_SECRET;

if (!SECRET) {
    throw new Error("JWT_SECRET is not configured");
}

// User registration
router.post("/register", async (req, res) =&gt; {
    try {
        const { username, password } = req.body;

        if (
            typeof username !== "string" ||
            typeof password !== "string" ||
            username.trim().length &lt; 3 ||
            username.length &gt; 50 ||
            password.length &lt; 8 ||
            password.length &gt; 128
        ) {
            return res.status(400).json({
                message: "Invalid username or password"
            });
        }

        const hashedPassword = await bcrypt.hash(password, 12);

        db.run(
            "INSERT INTO users (username, password) VALUES (?, ?)",
            [username.trim(), hashedPassword],
            function (err) {
                if (err) {
                    return res.status(409).json({
                        message: "Username already exists"
                    });
                }

                res.status(201).json({
                    message: "Registration successful",
                    userId: this.lastID
                });
            }
        );
    } catch (error) {
        res.status(500).json({
            message: "Registration failed"
        });
    }
});

// User login
router.post("/login", (req, res) =&gt; {
    const { username, password } = req.body;

    if (
        typeof username !== "string" ||
        typeof password !== "string"
    ) {
        return res.status(400).json({
            message: "Invalid login details"
        });
    }

    db.get(
        "SELECT * FROM users WHERE username = ?",
        [username.trim()],
        async (err, user) =&gt; {
            if (err) {
                return res.status(500).json({
                    message: "Server error"
                });
            }

            if (
                !user ||
                !(await bcrypt.compare(password, user.password))
            ) {
                return res.status(401).json({
                    message: "Invalid username or password"
                });
            }

            const token = jwt.sign(
                {
                    id: user.id,
                    username: user.username
                },
                SECRET,
                { expiresIn: "1h" }
            );

            res.json({
                message: "Login successful",
                token,
                user: {
                    id: user.id,
                    username: user.username
                }
            });
        }
    );
});

module.exports = router;
</code></pre></div></div><h3><span><strong>Step 5: Connect authentication routes</strong></span></h3><p><span>In </span><code><span>server/server.js</span></code><span>, add:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const authRoutes = require("./auth/auth");

app.use("/auth", authRoutes);</code></pre></div></div><p><span>Place these lines after </span><code><span>app.use(express.json())</span></code><span>.</span></p><h3><span><strong>Step 6: Create secret configuration</strong></span></h3><p><span>Install dotenv:</span></p><div><div><pre dir="ltr"><code data-language="bash">npm install dotenv</code></pre></div></div><p><span>Create:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

touch .env</code></pre></div></div><p><span>Inside </span><code><span>server/.env</span></code><span>:</span></p><div><div><pre dir="ltr"><code data-language="env">JWT_SECRET=replace_with_a_long_random_secret</code></pre></div></div><p><span>Generate a strong secret in Linux:</span></p><div><div><pre dir="ltr"><code data-language="bash">openssl rand -hex 32</code></pre></div></div><p><span>Use its output as the value of </span><code><span>JWT_SECRET</span></code><span>. Add </span><code><span>.env</span></code><span> to </span><code><span>server/.gitignore</span></code><span> so the secret is not uploaded to GitHub.</span></p><p><span>At the top of </span><code><span>server.js</span></code><span>, add:</span></p><div><div><pre dir="ltr"><code data-language="javascript">require("dotenv").config();</code></pre></div></div><h3><span><strong>Step 7: Test registration</strong></span></h3><p><span>Start the server:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

node server.js</code></pre></div></div><p><span>In another terminal, test registration:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl -X POST http://localhost:3000/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"student1","password":"Student@12345"}'</code></pre></div></div><p><span>Expected response:</span></p><div><div><pre dir="ltr"><code data-language="json">{
  "message": "Registration successful",
  "userId": 1
}</code></pre></div></div><p><span>Test login:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl -X POST http://localhost:3000/auth/login \
-H "Content-Type: application/json" \
-d '{"username":"student1","password":"Student@12345"}'</code></pre></div></div><p><span>Expected: login successful and a JWT token.</span></p><div>Stage 2 completed</div><p><span>This implements backend registration and login APIs. Your React frontend still needs registration and login screens, and must use the returned token for authenticated requests.</span></p><h2><span><strong>Stage 3 – Private messaging using Socket.IO rooms</strong></span></h2><div>Implementation</div><p><span><span><strong>Objective:</strong></span></span><span> Send messages to a particular user instead of broadcasting to everyone.</span></p><p><span>For example:</span></p><ul><li><div><div><p><span>Student A sends a message to Student B.</span></p></div></div></li><li><div><div><p><span>Student B receives the message.</span></p></div></div></li><li><div><div><p><span>Student C cannot receive that private message.</span></p></div></div></li></ul><h3><span><strong>Step 1: Create authentication middleware</strong></span></h3><p><span>Create:</span></p><p><code><span>server/auth/middleware.js</span></code></p><div><div><pre dir="ltr"><code data-language="javascript">const jwt = require("jsonwebtoken");

function authenticateSocket(socket, next) {
    const token = socket.handshake.auth.token;

    try {
        const decoded = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        socket.user = decoded;
        next();
    } catch (error) {
        next(new Error("Authentication failed"));
    }
}

module.exports = authenticateSocket;</code></pre></div></div><h3><span><strong>Step 2: Add private messaging</strong></span></h3><p><span>In </span><code><span>server/server.js</span></code><span>, import:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const authenticateSocket =
    require("./auth/middleware");</code></pre></div></div><p><span>Replace the existing Socket.IO connection section with:</span></p><div><div><pre dir="ltr"><code data-language="javascript">
io.use(authenticateSocket);

io.on("connection", (socket) =&gt; {
    const userId = socket.user.id;

    // Every user joins their personal room
    socket.join(`user_${userId}`);

    console.log("Authenticated user:", userId);

    socket.on("private_message", (data) =&gt; {
        const receiverId = Number(data.receiverId);
        const message = data.message;

        if (
            !Number.isSafeInteger(receiverId) ||
            receiverId &lt;= 0 ||
            typeof message !== "string" ||
            !message.trim() ||
            message.length &gt; 2000
        ) {
            return;
        }

        db.get(
            "SELECT id, username FROM users WHERE id = ?",
            [receiverId],
            (err, receiver) =&gt; {
                if (err || !receiver) {
                    socket.emit("message_error", {
                        message: "Receiver not found"
                    });
                    return;
                }

                db.run(
                    `INSERT INTO messages
                    (sender_id, receiver_id, username, message)
                    VALUES (?, ?, ?, ?)`,
                    [
                        userId,
                        receiverId,
                        socket.user.username,
                        message.trim()
                    ],
                    function (err) {
                        if (err) {
                            socket.emit("message_error", {
                                message: "Message not saved"
                            });
                            return;
                        }

                        const savedMessage = {
                            id: this.lastID,
                            senderId: userId,
                            receiverId,
                            username: socket.user.username,
                            text: message.trim()
                        };

                        // Send to receiver
                        io.to(`user_${receiverId}`).emit(
                            "receive_private_message",
                            savedMessage
                        );

                        // Send a copy to sender
                        socket.emit(
                            "receive_private_message",
                            savedMessage
                        );
                    }
                );
            }
        );
    });

    socket.on("disconnect", () =&gt; {
        console.log("User disconnected:", userId);
    });
});
</code></pre></div></div><p><span>This code uses the authenticated sender ID from the JWT, not a sender ID supplied by the browser.</span></p><h3><span><strong>Step 3: Connect frontend to authenticated Socket.IO</strong></span></h3><p><span>File:</span></p><p><code><span>client/src/App.jsx</span></code></p><p><span>Use the Socket.IO client:</span></p><div><div><pre dir="ltr"><code data-language="javascript">import { io } from "socket.io-client";

const socket = io("http://localhost:3000", {
    autoConnect: false
});</code></pre></div></div><p><span>After successful login, connect:</span></p><div><div><pre dir="ltr"><code data-language="javascript">socket.auth = {
    token: localStorage.getItem("token")
};

socket.connect();</code></pre></div></div><p><span>Send a private message:</span></p><div><div><pre dir="ltr"><code data-language="javascript">socket.emit("private_message", {
    receiverId: 2,
    message: "Hello Student B"
});</code></pre></div></div><p><span>Receive a message:</span></p><div><div><pre dir="ltr"><code data-language="javascript">useEffect(() =&gt; {
    const handleMessage = (data) =&gt; {
        setMessages((previous) =&gt; [
            ...previous,
            data
        ]);
    };

    socket.on("receive_private_message", handleMessage);

    return () =&gt; {
        socket.off("receive_private_message", handleMessage);
    };
}, []);</code></pre></div></div><p><span>Here, </span><code><span>receiverId: 2</span></code><span> is an example. In the actual application, select the recipient from the registered users list.</span></p><p><span><span><strong>Important:</strong></span></span><span> Add authenticated APIs for retrieving conversation history and users before considering private messaging complete. Also add database access checks so only conversation participants can read a conversation.</span></p><h2><span><strong>Stage 4 – Online status and typing indicators</strong></span></h2><p><span><span><strong>Objective:</strong></span></span><span> Show whether a user is online and when someone is typing.</span></p><h3><span><strong>Step 1: Update backend</strong></span></h3><p><span>Inside the Socket.IO connection handler in </span><code><span>server.js</span></code><span>, add:</span></p><div><div><pre dir="ltr"><code data-language="javascript">// Notify users when someone comes online
socket.broadcast.emit("user_online", {
    userId: socket.user.id,
    username: socket.user.username
});

// Typing indicator
socket.on("typing", (receiverId) =&gt; {
    if (!Number.isSafeInteger(receiverId)) return;

    io.to(`user_${receiverId}`).emit("user_typing", {
        userId: socket.user.id,
        username: socket.user.username
    });
});

// Stop typing
socket.on("stop_typing", (receiverId) =&gt; {
    if (!Number.isSafeInteger(receiverId)) return;

    io.to(`user_${receiverId}`).emit("user_stop_typing", {
        userId: socket.user.id
    });
});</code></pre></div></div><h3><span><strong>Step 2: Frontend typing event</strong></span></h3><p><span>In </span><code><span>client/src/App.jsx</span></code><span>:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const handleTyping = () =&gt; {
    socket.emit("typing", selectedUser.id);
};</code></pre></div></div><p><span>Add to your message input:</span></p><div><div><pre dir="ltr"><code data-language="javascript">&lt;input
    type="text"
    placeholder="Type a message..."
    onChange={handleTyping}
/&gt;</code></pre></div></div><p><span>Listen for typing:</span></p><div><div><pre dir="ltr"><code data-language="javascript">useEffect(() =&gt; {
    const typingHandler = (data) =&gt; {
        setTypingUser(data.username);
    };

    socket.on("user_typing", typingHandler);

    return () =&gt; {
        socket.off("user_typing", typingHandler);
    };
}, []);</code></pre></div></div><p><span>Display:</span></p><div><div><pre dir="ltr"><code data-language="javascript">{typingUser &amp;&amp; (
    &lt;p&gt;{typingUser} is typing...&lt;/p&gt;
)}</code></pre></div></div><p><span>Use a short timeout to clear the typing indicator when no further typing event arrives. Also emit </span><code><span>stop_typing</span></code><span> when the user stops typing.</span></p><h3><span><strong>Step 3: Online status</strong></span></h3><p><span>Maintain a server-side map of connected user IDs and socket connections. This is important because one user may have multiple browser tabs.</span></p><p><span>When a user disconnects, remove only that socket. Mark the user offline only when no active sockets remain.</span></p><h2><span><strong>Stage 5 – Internet accessibility using Cloudflare Tunnel</strong></span></h2><p><span><span><strong>Objective:</strong></span></span><span> Allow people outside your local network to access your application.</span></p><div>Deployment stage</div><p><span>Initially, your project works only on your computer:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">http://localhost:5173</code></pre></div></div><p><span>Cloudflare Tunnel can provide an externally accessible HTTPS address.</span></p><h3><span><strong>Step 1: Install Cloudflare Tunnel</strong></span></h3><p><span>On Ubuntu/Debian-based Linux:</span></p><div><div><pre dir="ltr"><code data-language="bash">sudo apt update

sudo apt install cloudflared</code></pre></div></div><p><span>If your Linux distribution does not provide this package, follow the official installation instructions:</span></p><span><a href="https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/?utm_source=chatgpt.com"><span><span>Cloudflare Tunnel installation guide</span></span></a></span><h3><span><strong>Step 2: Start backend</strong></span></h3><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

node server.js</code></pre></div></div><h3><span><strong>Step 3: Start frontend</strong></span></h3><p><span>Open another terminal:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/client

npm run dev</code></pre></div></div><h3><span><strong>Step 4: Create a temporary tunnel</strong></span></h3><p><span>Open another terminal:</span></p><div><div><pre dir="ltr"><code data-language="bash">cloudflared tunnel --url http://localhost:5173</code></pre></div></div><p><span>Cloudflare will provide a temporary HTTPS URL.</span></p><p><span>For example:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">https://example.trycloudflare.com</code></pre></div></div><p><span>This is an example, not your actual URL.</span></p><p><span><span><strong>Important:</strong></span></span><span> Do not expose the current prototype publicly. Before deploying, implement all authentication and authorization checks, restrict allowed origins, add rate limiting and input validation, use HTTPS, and review database security. The frontend and backend must also be configured to use the correct public backend URL.</span></p><p><span>For a permanent deployment, use a managed Cloudflare Tunnel with your own domain and appropriate access controls.</span></p><h2><span><strong>Stage 6 – Security implementation</strong></span></h2><p><span><span><strong>Objective:</strong></span></span><span> Protect user accounts and private messages.</span></p><p><span>The Wiki identifies these security requirements:</span></p><div><div>
Security feature | Purpose
-- | --
HTTPS | Protect communication in transit
Authentication | Verify user identity
Authorization | Control access to private chats
Rate limiting | Reduce spam and abuse
Input validation | Prevent invalid input
End-to-end encryption | Protect message contents from intermediaries

</div></div><h3><span><strong>Step 1: Install rate limiting</strong></span></h3><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

npm install express-rate-limit</code></pre></div></div><p><span>In </span><code><span>server.js</span></code><span>, add:</span></p><div><div><pre dir="ltr"><code data-language="javascript">const rateLimit = require("express-rate-limit");

const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 10,
    standardHeaders: "draft-8",
    legacyHeaders: false
});

app.use("/auth", authLimiter);</code></pre></div></div><p><span>This limits authentication requests.</span></p><h3><span><strong>Step 2: Add authentication checks</strong></span></h3><p><span>All private-message APIs must verify the JWT and confirm that the logged-in user is allowed to access the requested conversation.</span></p><p><span>Do not trust a user ID sent by the frontend as proof of identity.</span></p><h3><span><strong>Step 3: Protect configuration files</strong></span></h3><p><span>Create or update:</span></p><p><code><span>MyWhatsApp/server/.gitignore</span></code></p><div><div><pre dir="ltr"><code data-language="gitignore">node_modules/
.env
database/*.db
database/*.db-shm
database/*.db-wal</code></pre></div></div><p><span>Do not upload passwords, JWT secrets or private database files to GitHub.</span></p><h3><span><strong>Step 4: End-to-end encryption</strong></span></h3><p><span>End-to-end encryption is a separate advanced implementation. HTTPS alone is not end-to-end encryption.</span></p><p><span>For a real messaging application, use an established, reviewed protocol and library rather than creating your own cryptography.</span></p><div>Part 9 development plan explained</div><h1><span><strong>Final project testing – Linux commands</strong></span></h1><p><span>After implementing the stages, follow this process.</span></p><h2><span><strong>1. Check project files</strong></span></h2><p><span>Run:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp

find . -maxdepth 3 -type f \
-not -path "*/node_modules/*"</code></pre></div></div><p><span>Check backend dependencies:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

npm install

npm list --depth=0</code></pre></div></div><p><span>Check frontend dependencies:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/client

npm install

npm list --depth=0</code></pre></div></div><h2><span><strong>2. Run backend</strong></span></h2><p><span>Terminal 1:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

node server.js</code></pre></div></div><p><span>Expected:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">SQLite database connected
Server running on port 3000</code></pre></div></div><p><span>Test backend:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl http://localhost:3000</code></pre></div></div><p><span>Expected:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">MyWhatsApp Server is Running!</code></pre></div></div><h2><span><strong>3. Run frontend</strong></span></h2><p><span>Terminal 2:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/client

npm run dev</code></pre></div></div><p><span>Expected:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">Local: http://localhost:5173/</code></pre></div></div><p><span>Open your browser:</span></p><p><code><span>http://localhost:5173</span></code></p><h2><span><strong>4. Check whether files are running correctly</strong></span></h2><p><span>Terminal 3:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl -I http://localhost:5173</code></pre></div></div><p><span>Check backend:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl -i http://localhost:3000</code></pre></div></div><p><span>Check ports:</span></p><div><div><pre dir="ltr"><code data-language="bash">ss -ltnp | grep -E ':3000|:5173'</code></pre></div></div><p><span>Check database:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd ~/MyWhatsApp/server

sqlite3 database/chatapp.db \
"SELECT id, username, message FROM messages;"</code></pre></div></div><h2><span><strong>5. Final project testing checklist</strong></span></h2><div><div><p><span><span><strong>Project testing progress</strong></span></span></p><h1><span><strong>0</strong></span><span><strong>/</strong></span><span><strong>12</strong></span></h1></div><div><input type="checkbox" disabled=""><label><span><span>Backend starts successfully on port 3000</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Frontend starts successfully on port 5173</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>SQLite database is created</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Registration API works</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Login API works</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Incorrect passwords are rejected</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Authenticated users can connect through Socket.IO</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Private messages reach the intended recipient</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Messages remain saved after restarting the backend</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Typing indicator works</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Online status is updated correctly</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Security and authorization checks are implemented</span></span></label></div></div><p><span><span><strong>One important correction:</strong></span></span><span> Part 8 and Part 9 are upgrades to your existing application, not separate applications. Keep your existing </span><code><span>client</span></code><span> and </span><code><span>server</span></code><span> folders. Also, the Part 9 server code replaces the original prototype's connection handler; do not paste multiple competing </span><code><span>io.on("connection")</span></code><span> blocks without integrating their events.</span></p><p><span>For Part 8, the original Wiki uses </span><code><span>data.text</span></code><span> for messages. Keep that field consistent in your frontend and backend.</span></p><p><span><span><strong>Next step:</strong></span></span><span> I can help you integrate these changes into your existing actual </span><code><span>App.jsx</span></code><span>, </span><code><span>server.js</span></code><span>, and other files, checking each file for errors rather than creating duplicate code.</span></p></div></div></div></div></div></div></div></div></div></div></div><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><div><div><div><div><div><div><div><div><div><div><div><h1><span><strong>Stage 2: User Registration and Login – Complete Code</strong></span></h1><p><span>In this stage, we will add </span><span><span><strong>User Registration, Login, Secure Password Hashing and Authentication</strong></span></span><span> to your existing WhatsApp-like Chat Application.</span></p><p><span>Since your Stage 1 SQLite database is already connected, we will continue using the same SQLite database. We will not install or create another database.</span></p><p><div>Stage 1: SQLite Database – Already completed</div> <div>Stage 2: User Authentication – New development</div></p><h2><span><strong>1. What will we develop?</strong></span></h2><p><span>After completing this stage, your application will have these features:</span></p><ol><li><div><div><p><span>New users can register an account.</span></p></div></div></li><li><div><div><p><span>Users can log in using email and password.</span></p></div></div></li><li><div><div><p><span>Passwords are stored securely using bcrypt hashing.</span></p></div></div></li><li><div><div><p><span>Each user gets an individual account.</span></p></div></div></li><li><div><div><p><span>JWT authentication verifies logged-in users.</span></p></div></div></li><li><div><div><p><span>Users can log out.</span></p></div></div></li><li><div><div><p><span>Only authenticated users can access the chat.</span></p></div></div></li><li><div><div><p><span>User information is stored permanently in SQLite.</span></p></div></div></li></ol><div><div><div><div><a href="https://images.openai.com/static-rsc-4/AcZ2GXMLQPt1VpHrqy2co9Y9kDyCmwqCJSUKq2GvwKA82xngRmNCoNYsLZnJE3xeTLhHQYgqOcxZ6mAJy_4Skk0XpB4qbD5hOaiQRpPXxld42x8L-CWcTI9_ixlTK0ELjD238KPH_31qztMaws1YpLnfsnJVf21leDQMKctMI1k?purpose=inline">Build WhatsApp clone using CometChat Angular UI Kit</a></div></div><div><div><a href="https://images.openai.com/static-rsc-4/fZQB-ntzgTwMtYyY3alLFtObtNksFXM7-urpF3sjY9St5hmAIsUqpRHvTY9r7EA6UX0emutFHcbeemwGUt5QPTnanpdtJpKGPM3UKAtbYscaXen77uzdVy2JI8uFUqTJHps9RnDjoTCr3HdSFzBcsueY0jYqPEWgnhtasTw-4yw?purpose=inline">ChatConnect Messenger — built with AI on Blink</a></div></div></div><div><div><div><a href="https://images.openai.com/static-rsc-4/aJ4K3mcsncb8WlZAqKkk8ojNwZI4vGJlaJEzjHzpNcnu9ZZMJJVWD6AjAgdIfnAoYyE4ImwT6vhCuURW3cDN4NWWzwIHQdWO2Xev86njiKZeZvfBPu_oKxokM40pYy3x5M-6_bzvkcHtGmk7tVipvuGZnQTzEZ2bLubjrxaxgbk?purpose=inline">WhatsApp Beta - Download e instalação gratuitos no Windows | Microsoft Store</a></div></div><div><div><div>6</div></div></div></div></div><h2><span><strong>2. Final project folder structure</strong></span></h2><p><span>Open your existing project in VS Code.</span></p><p><span>Your project folder should look like this:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">mywhatsapp/
│
├── server/
│   │
│   ├── database/
│   │   ├── db.js
│   │   └── Chatapp.db
│   │
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── routes/
│   │   └── authRoutes.js
│   │
│   ├── .env
│   ├── .gitignore
│   ├── package.json
│   └── server.js
│
└── client/
    │
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   ├── main.jsx
    │   │
    │   └── components/
    │       ├── Login.jsx
    │       └── Register.jsx
    │
    ├── package.json
    └── index.html</code></pre></div></div><p><span><span><strong>Important:</strong></span></span><span> Keep your existing </span><code><span>Chatapp.db</span></code><span> file. Do not delete it.</span></p><p><span>Your existing SQLite setup uses the </span><code><span>server/database</span></code><span> folder. </span><span><div><span><span>SQLite ChatApp Database Guide.png</span></span></div></span></p><h2><span><strong>3. Install backend packages</strong></span></h2><p><span>Open the VS Code terminal.</span></p><p><span>First, go to your project directory:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd mywhatsapp</code></pre></div></div><p><span>Go to the server folder:</span></p><div><div><pre dir="ltr"><code data-language="bash">cd server</code></pre></div></div><p><span>Install the required packages:</span></p><div><div><pre dir="ltr"><code data-language="bash">npm install express cors socket.io sqlite3 bcryptjs jsonwebtoken dotenv</code></pre></div></div><p><span>Install nodemon:</span></p><div><div><pre dir="ltr"><code data-language="bash">npm install --save-dev nodemon</code></pre></div></div><p><span>These packages have the following purposes:</span></p><div><div>
Package | Purpose
-- | --
express | Backend server
sqlite3 | SQLite database
bcryptjs | Password hashing
jsonwebtoken | User authentication
cors | Frontend-backend connection
socket.io | Real-time messaging
dotenv | Secure environment settings

</div></div><p><span>Click </span><span><span><strong>Login</strong></span></span><span>.</span></p><p><span>Expected response:</span></p><div><div><pre dir="ltr"><code data-language="plaintext">Login successful</code></pre></div></div><p><span>You will enter the chat application.</span></p><div><div><a href="https://images.openai.com/static-rsc-4/aJ4K3mcsncb8WlZAqKkk8ojNwZI4vGJlaJEzjHzpNcnu9ZZMJJVWD6AjAgdIfnAoYyE4ImwT6vhCuURW3cDN4NWWzwIHQdWO2Xev86njiKZeZvfBPu_oKxokM40pYy3x5M-6_bzvkcHtGmk7tVipvuGZnQTzEZ2bLubjrxaxgbk?purpose=inline">WhatsApp Beta - Download e instalação gratuitos no Windows | Microsoft Store</a><div><a href="https://apps.microsoft.com/detail/9nbdxk71nk08?gl=BR&amp;hl=pt-BR&amp;utm_source=chatgpt.com"><span>apps.microsoft.com</span></a></div></div></div><h2><span><strong>18. Verify the password is securely hashed</strong></span></h2><p><span>Open SQLite:</span></p><div><div><pre dir="ltr"><code data-language="bash">sqlite3 database/Chatapp.db</code></pre></div></div><p><span>Run:</span></p><div><div><pre dir="ltr"><code data-language="sql">SELECT id, username, email, password FROM users;</code></pre></div></div><p><span>Example output (illustrative):</span></p><div><div><pre dir="ltr"><code data-language="plaintext">1|Rahul|rahul@gmail.com|$2b$12$...</code></pre></div></div><p><span>The password will appear as a bcrypt hash, not as </span><code><span>Rahul@12345</span></code><span>.</span></p><h2><span><strong>19. Test APIs using Linux commands</strong></span></h2><p><span>You can test registration without opening the frontend.</span></p><p><span><span><strong>Test registration:</strong></span></span></p><div><div><pre dir="ltr"><code data-language="bash">curl -X POST http://localhost:3000/api/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"Amit","email":"amit@gmail.com","password":"Amit@12345"}'</code></pre></div></div><p><span>Expected response:</span></p><div><div><pre dir="ltr"><code data-language="json">{
  "message": "Registration successful",
  "token": "...",
  "user": {
    "id": 1,
    "username": "Amit",
    "email": "amit@gmail.com"
  }
}</code></pre></div></div><p><span><span><strong>Test login:</strong></span></span></p><div><div><pre dir="ltr"><code data-language="bash">curl -X POST http://localhost:3000/api/auth/login \
-H "Content-Type: application/json" \
-d '{"email":"amit@gmail.com","password":"Amit@12345"}'</code></pre></div></div><p><span><span><strong>Test protected profile API:</strong></span></span></p><p><span>Copy the token received from login:</span></p><div><div><pre dir="ltr"><code data-language="bash">curl http://localhost:3000/api/profile \
-H "Authorization: Bearer YOUR_TOKEN"</code></pre></div></div><p><span>Expected response:</span></p><div><div><pre dir="ltr"><code data-language="json">{
  "id": 1,
  "username": "Amit",
  "email": "amit@gmail.com"
}</code></pre></div></div><h2><span><strong>20. Final application workflow</strong></span></h2><div><h2><span><strong>My WhatsApp – Stage 2</strong></span></h2><ol><li><div><div><p><span><span><strong>Open application</strong></span></span></p><p><code><span>http://localhost:5173</span></code></p></div></div></li><li><div><div><p><span><span><strong>Register account</strong></span></span></p><p><span>Enter username, email and password.</span></p></div></div></li><li><div><div><p><span><span><strong>Save account</strong></span></span></p><p><span>SQLite stores user information and bcrypt password hash.</span></p></div></div></li><li><div><div><p><span><span><strong>Login</strong></span></span></p><p><span>Backend verifies email and password.</span></p></div></div></li><li><div><div><p><span><span><strong>Generate JWT token</strong></span></span></p><p><span>Server creates an authentication token.</span></p></div></div></li><li><div><div><p><span><span><strong>Open chat</strong></span></span></p><p><span>Authenticated users can see other registered users.</span></p></div></div></li><li><div><div><p><span><span><strong>Send messages</strong></span></span></p><p><span>Socket.IO sends messages and SQLite saves them.</span></p></div></div></li></ol></div><h2><span><strong>21. Important checks before running</strong></span></h2><ul><li><div><div><p><span>Make sure your existing </span><code><span>messages</span></code><span> table has </span><code><span>sender_id</span></code><span>, </span><code><span>receiver_id</span></code><span>, </span><code><span>username</span></code><span> and </span><code><span>message</span></code><span> columns.</span></p></div></div></li><li><div><div><p><span>If it does not have a </span><code><span>created_at</span></code><span> column, remove </span><code><span>created_at</span></code><span> from the history SELECT query in </span><code><span>server.js</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Keep the existing </span><code><span>Chatapp.db</span></code><span> file.</span></p></div></div></li><li><div><div><p><span>Do not run a second backend server on port 3000.</span></p></div></div></li><li><div><div><p><span>Use HTTPS and secure token storage when deploying the application publicly. The example uses browser localStorage for simplicity.</span></p></div></div></li></ul><h2><span><strong>22. Stage completion checklist</strong></span></h2><div><div><p><span><span><strong>Stage 2 progress</strong></span></span></p><div>0/13 completed</div></div><div><input type="checkbox" disabled=""><label><span><span>Install bcryptjs and jsonwebtoken</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create users table in SQLite</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create server/.env</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create middleware/auth.js</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create routes/authRoutes.js</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Update server/server.js</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create Register.jsx</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Create Login.jsx</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Update App.jsx and App.css</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Run backend and frontend</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Register two different accounts</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Test login and logout</span></span></label></div><div><input type="checkbox" disabled=""><label><span><span>Verify hashed passwords in SQLite</span></span></label></div></div><p><span><span><strong>Next development stage:</strong></span></span><span> Stage 3 – Private Messaging and User-to-User Chat History.</span></p><p><span>Before moving to Stage 3, run Stage 2 and check that two different users can register and log in successfully. If you share your current </span><code><span>server.js</span></code><span>, </span><code><span>database/db.js</span></code><span> and </span><code><span>client/src/App.jsx</span></code><span>, I can also integrate this authentication code into your exact existing project without breaking Stage 1.</span></p></div></div></div></div></div></div></div></div></div></div></div><!--EndFragment-->
</body>
</html>