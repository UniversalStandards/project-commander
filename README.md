# 🚀 GitHub Project Commander

> **Production-ready GitHub Projects V2 management dashboard with drag & drop kanban boards, real-time sync, and beautiful UI**

[![Live Demo](https://img.shields.io/badge/demo-live-success)](https://universalstandards.github.io/project-commander/)
[![GitHub](https://img.shields.io/github/license/universalstandards/project-commander)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/universalstandards/project-commander)](https://github.com/universalstandards/project-commander/stargazers)

Transform your GitHub Projects experience with a powerful, intuitive interface that makes project management effortless.

![Project Commander Screenshot](https://via.placeholder.com/1200x600/1f2937/3b82f6?text=GitHub+Project+Commander)

## ✨ Features

### 🎯 **Core Functionality**
- **Real GitHub Projects V2 Integration** - Full GraphQL API implementation
- **Drag & Drop Kanban** - Smooth, intuitive card movement with instant GitHub sync
- **Multi-Project Support** - Switch between personal and organization projects
- **Real-time Sync** - All changes update GitHub immediately
- **Smart Caching** - Offline support with localStorage caching

### 🎨 **User Experience**
- **Beautiful Themes** - 9 gorgeous background themes (gradients, solids, matrix, ocean)
- **3 View Modes** - Board, List, and Analytics views
- **Right-Click Menus** - Quick actions on columns and cards
- **Command Palette** - Power-user shortcuts (⌘K)
- **Live Search** - Filter across all issues instantly

### 💪 **Power Features**
- **Complete CRUD** - Create, Read, Update, Delete issues
- **Priority Management** - Visual priority indicators (High/Medium/Low)
- **Label Support** - GitHub labels with colors
- **Assignee Tracking** - See who's working on what
- **Export Data** - Save projects as JSON
- **Analytics Dashboard** - Track velocity and completion rates

### 🔐 **Security & Privacy**
- **Local Storage Only** - Your token never leaves your browser
- **No Server Required** - Pure client-side application
- **GitHub OAuth Ready** - Secure token management
- **Rate Limit Protection** - Smart API usage with retry logic

## 🚀 Quick Start

### **Option 1: Use GitHub Pages (Recommended)**

1. **Get Your GitHub Token**
   - Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new?scopes=repo,project&description=GitHub%20Project%20Commander)
   - Select scopes: `repo` + `project`
   - Generate and copy token

2. **Visit the Live Demo**
   - Open: [universalstandards.github.io/project-commander](https://universalstandards.github.io/project-commander/)
   - Click "Connect with API Token"
   - Paste your token
   - Start managing projects!

### **Option 2: Deploy Your Own**

```bash
# Clone the repository
git clone https://github.com/universalstandards/project-commander.git
cd project-commander

# Open in browser
open index.html
# or
python -m http.server 8000
# Then visit: http://localhost:8000
```

### **Option 3: Fork and Customize**

1. Fork this repository
2. Enable GitHub Pages (Settings → Pages → Deploy from main branch)
3. Access at `https://yourusername.github.io/project-commander/`

## 📖 Usage Guide

### **First Time Setup**

1. **Create a Personal Access Token**
   - Scopes needed: `repo`, `project`
   - Classic token recommended for full compatibility

2. **Connect to GitHub**
   - Click "Connect with API Token"
   - Paste your token
   - Your token is stored locally in your browser only

3. **Select a Project**
   - Click the project dropdown in the header
   - Choose from your personal or organization projects
   - The project loads instantly with smart caching

### **Managing Issues**

- **Create Issue**: Click the `+` button in any column
- **Move Issue**: Drag and drop between columns
- **Edit Issue**: Right-click card → Edit Title
- **Delete Issue**: Right-click card → Delete
- **Change Priority**: Right-click card → Priority → Select level
- **Add Color**: Right-click card → Card Color → Pick color

### **Customization**

- **Change Background**: Settings (⚙️) → Background Theme → Select theme
- **Switch Views**: Use the view toggle buttons (Board/List/Analytics)
- **Search**: Use the search bar to filter issues
- **Export**: Settings → Export → Export as JSON

### **Keyboard Shortcuts**

- `⌘K` / `Ctrl+K` - Open command palette
- `Esc` - Close modals and menus
- `Enter` - Confirm when editing

## 🏗️ Architecture

### **Tech Stack**
- **React 18** - Modern UI framework
- **Tailwind CSS** - Utility-first styling
- **GitHub GraphQL API** - Real-time data sync
- **GitHub REST API** - Additional functionality
- **LocalStorage** - Caching and token storage

### **Key Components**
- `GitHubService` - API interaction layer
- `CacheManager` - Smart caching system
- `GitHubProjectDashboard` - Main component
- Context menus, drag & drop, notifications

### **Data Flow**
```
User Action → Optimistic UI Update → GitHub API Call → Cache Update → Confirmation
```

## 🔧 Configuration

### **Required GitHub Token Scopes**
- `repo` - Full access to repositories
- `project` - Manage GitHub Projects V2

### **API Rate Limits**
- **Authenticated**: 5,000 requests/hour
- **GraphQL**: Calculated by query complexity
- The app includes automatic rate limit protection and retry logic

### **Browser Support**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📊 API Integration Details

### **GitHub Projects V2 API**
This app uses the official GitHub Projects V2 (GraphQL) API:

- **Query Projects**: Fetch user and organization projects
- **Get Project Details**: Load columns, issues, and metadata
- **Update Fields**: Drag & drop updates status fields
- **Create Items**: Add draft issues to projects
- **Delete Items**: Remove issues from projects

### **Rate Limit Handling**
- Implements exponential backoff
- Respects rate limit headers
- Shows user-friendly notifications
- Caches responses to minimize API calls

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit your changes** (`git commit -m 'Add amazing feature'`)
4. **Push to the branch** (`git push origin feature/amazing-feature`)
5. **Open a Pull Request**

### **Development Setup**

```bash
# Clone your fork
git clone https://github.com/yourusername/project-commander.git

# No build step needed! Just open index.html
open index.html
```

### **Code Style**
- Use functional React components
- Follow existing patterns
- Add comments for complex logic
- Test with real GitHub projects

## 📝 Changelog

### v1.0.0 (2024)
- Initial production release
- Full GitHub Projects V2 integration
- Drag & drop kanban boards
- Multi-project support
- 9 beautiful themes
- Analytics dashboard
- Export functionality

## 🐛 Known Issues

- Draft issues don't have issue numbers (GitHub API limitation)
- Some advanced field types not yet supported
- Bulk operations coming in v1.1

## 🗺️ Roadmap

- [ ] GitHub OAuth integration (no token needed)
- [ ] Bulk issue operations
- [ ] Advanced field type support (iteration, relationships)
- [ ] Keyboard navigation
- [ ] Dark/Light mode toggle
- [ ] Mobile app (React Native)
- [ ] Desktop app (Electron)
- [ ] Team collaboration features
- [ ] Custom automations

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 🙏 Acknowledgments

- Built with ❤️ using React and Tailwind CSS
- Powered by GitHub Projects V2 API
- Icons by [Lucide](https://lucide.dev/)
- Inspired by the need for a better project management experience

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/universalstandards/project-commander/issues)
- **Discussions**: [GitHub Discussions](https://github.com/universalstandards/project-commander/discussions)
- **Documentation**: This README

## ⭐ Show Your Support

If you find this project helpful, please consider giving it a star! It helps others discover the tool and motivates continued development.

---

**Made with 💙 by the open source community**

[Report Bug](https://github.com/universalstandards/project-commander/issues) · [Request Feature](https://github.com/universalstandards/project-commander/issues) · [Documentation](#)
