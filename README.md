# 📸 Cap! - Website Screenshot Capture Platform

A powerful web application that leverages the ApiFlash API to capture customizable website screenshots with advanced parameters. Built with React and Vite, this app provides an intuitive interface for generating high-quality screenshots while tracking API usage and maintaining a gallery of captured images.

*Transform any website into a screenshot with professional quality! 🚀✨*

![Cap! Screenshot Demo](https://github.com/user-attachments/assets/d471997f-a428-46eb-869e-abe2c249d535)

## ✨ Features

### 🎯 **Screenshot Generation System**
- **Customizable Parameters** - Control format, dimensions, ad blocking, and cookie banner removal
- **URL Input** - Capture screenshots from any website with simple URL entry
- **Quality Control** - Adjust width, height, and image format (JPEG/PNG)
- **Smart Defaults** - Automatic fallback values for optimal results
- **Error Handling** - Graceful handling of invalid URLs and API errors

### 🖼️ **Image Management**
- **Real-time Display** - Immediate preview of captured screenshots
- **Gallery System** - Persistent storage of all previously captured images
- **Query History** - Track and review all API calls made
- **Image Persistence** - Maintain screenshot collection across sessions

### 📊 **API Monitoring**
- **Quota Tracking** - Real-time display of remaining API calls
- **Usage Limits** - Monitor API consumption and plan accordingly
- **Status Updates** - Live feedback on API call success and remaining quota
- **Performance Metrics** - Track API efficiency and usage patterns

### 🎨 **User Experience**
- **Intuitive Interface** - Clean, responsive design for easy navigation
- **Form Validation** - Smart input handling with helpful error messages
- **Visual Feedback** - Clear indication of current query status
- **Responsive Design** - Works seamlessly on all devices

## 🚀 Technologies Used

- **React** - Component-based architecture with modern hooks and state management
- **Vite** - Fast build tool for development and production
- **ApiFlash API** - Professional screenshot capture service with advanced parameters
- **CSS3** - Modern styling with responsive design principles
- **JavaScript (ES6+)** - Modern JavaScript features and async operations
- **Fetch API** - Asynchronous HTTP requests for API communication

## 🎮 How to Use

1. **Enter Website URL** - Input the website you want to capture
2. **Customize Parameters** - Adjust format, dimensions, and quality settings
3. **Generate Screenshot** - Click submit to capture the website image
4. **View Results** - See your screenshot immediately on the page
5. **Monitor Usage** - Check remaining API calls and quota status
6. **Browse Gallery** - Review all previously captured screenshots

## 🛠️ How to Run

### **Getting Started**

1. **Clone the repository**:
   ```bash
   git clone https://github.com/imAryanL/Cap_Screenshot.git
   cd cap-screenshot-platform
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure API Key**:
   - Sign up for an ApiFlash account
   - Create a `.env.local` file with your access key:
   ```bash
   VITE_APP_ACCESS_KEY=your_api_flash_access_key_here
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser** and navigate to `http://localhost:5173`

### **Available Scripts**

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

##️ Architecture

### **Component Structure**
- **App Component** - Main application with API logic and state management
- **APIForm Component** - User input form for screenshot parameters
- **Gallery Component** - Display of previously captured images
- **Screenshot Display** - Real-time preview of current capture

### **API Integration**
- **ApiFlash Service** - Professional screenshot capture API
- **Parameter Management** - Dynamic query building with user inputs
- **Async Operations** - Fetch API with async/await for smooth performance
- **Error Handling** - Graceful fallbacks and user feedback

### **Data Management**
- **State Management** - React hooks for dynamic data handling
- **Image Storage** - Persistent collection of captured screenshots
- **Query History** - Track and display all API calls
- **Quota Monitoring** - Real-time API usage tracking

## 📱 Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 🎯 Learning Outcomes

This project demonstrates:
- **API Integration** - Working with external services and REST APIs
- **Asynchronous JavaScript** - Fetch API, async/await, and promise handling
- **Dynamic UI Updates** - Real-time interface updates based on API responses
- **Form Management** - User input handling and validation
- **State Management** - Complex application state with React hooks
- **Error Handling** - Graceful error management and user feedback

## 📄 License

This project is licensed under the Apache License, Version 2.0.

---

**📸 Ready to capture the web? Generate professional screenshots with customizable parameters and build your image collection! 🚀**
