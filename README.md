# 👋 Hey, I'm Weimeng Ding (Wilson) 🐼

💻 **Full-Stack Engineer** | ⚡ **AI-Native Builder** | 🚀 **Real-time Systems**

I build scalable, production-ready applications across web and mobile —  
with a strong focus on **real-time systems, performance, and user experience**.

Currently working with:
- ⚛️ React / React Native (Expo)
- 🚀 Node.js / .NET backend systems
- 🔗 GraphQL, REST & WebSocket
- ☁️ Docker, CI/CD & cloud infrastructure

I’ve built and shipped:
- 📱 Real-time mobile apps with offline-first architecture  
- 🏢 Enterprise systems supporting 10k+ daily transactions  
- 🤖 Local AI systems with memory, automation & LLM integration  

Always building. Always improving.

![Coding Gif](https://media.giphy.com/media/WUlplcMpOCEmTGBtBW/giphy.gif)

---

```jsx
import React from 'react';

const Wilson = () => {
  const developer = {
    name: 'Weimeng Ding',
    role: 'Full-Stack Engineer',
    focus: ['Real-time Systems', 'AI Applications', 'Mobile & Web'],
    stack: {
      frontend: ['React', 'React Native (Expo)', 'Next.js'],
      backend: ['Node.js', '.NET', 'GraphQL', 'REST'],
      data: ['PostgreSQL', 'Firebase', 'Redis'],
      devOps: ['Docker', 'CI/CD', 'Cloud']
    },
    location: 'Melbourne, AU',
    email: 'wilson.ding.wm@gmail.com',
    website: 'https://weimengding.online/'
  };

  return (
    <div>
      <h1>{developer.name}</h1>
      <p>{developer.role}</p>
    </div>
  );
};

export default Wilson;
