<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CP投票站 - 为你喜爱的CP投票</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Microsoft YaHei', sans-serif;
        }
        
        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
            background-image: linear-gradient(120deg, #fdfbfb 0%, #ebedee 100%);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            text-align: center;
            padding: 30px 0;
            margin-bottom: 30px;
            background: linear-gradient(135deg, #ff7eb3 0%, #ff758c 100%);
            border-radius: 15px;
            color: white;
            box-shadow: 0 10px 20px rgba(255, 118, 140, 0.2);
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.2);
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            max-width: 700px;
            margin: 0 auto;
        }
        
        .main-content {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .upload-section {
            flex: 1;
            min-width: 300px;
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
        }
        
        .vote-section {
            flex: 2;
            min-width: 300px;
        }
        
        .section-title {
            font-size: 1.6rem;
            color: #ff758c;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #ffebf0;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .section-title i {
            font-size: 1.4rem;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #555;
        }
        
        input[type="text"], textarea {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #eee;
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        input[type="text"]:focus, textarea:focus {
            border-color: #ff7eb3;
            outline: none;
            box-shadow: 0 0 0 3px rgba(255, 126, 179, 0.2);
        }
        
        .file-upload {
            position: relative;
            display: block;
            width: 100%;
            padding: 40px 20px;
            border: 2px dashed #ffb3c6;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            background-color: #fff9fb;
        }
        
        .file-upload:hover {
            background-color: #fff0f5;
            border-color: #ff7eb3;
        }
        
        .file-upload i {
            font-size: 2.5rem;
            color: #ff7eb3;
            margin-bottom: 10px;
        }
        
        #file-name {
            margin-top: 10px;
            font-size: 0.9rem;
            color: #777;
        }
        
        #preview-image {
            max-width: 100%;
            max-height: 200px;
            margin-top: 15px;
            border-radius: 10px;
            display: none;
        }
        
        .btn {
            padding: 14px 28px;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .submit-btn {
            background: linear-gradient(to right, #ff7eb3, #ff758c);
            color: white;
            width: 100%;
            margin-top: 10px;
        }
        
        .submit-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(255, 118, 140, 0.3);
        }
        
        .cp-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
        }
        
        .cp-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .cp-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.12);
        }
        
        .cp-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
        }
        
        .cp-info {
            padding: 20px;
        }
        
        .cp-name {
            font-size: 1.4rem;
            font-weight: 700;
            color: #ff758c;
            margin-bottom: 8px;
        }
        
        .cp-description {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 15px;
            line-height: 1.5;
        }
        
        .vote-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid #f0f0f0;
        }
        
        .vote-count {
            font-weight: 700;
            font-size: 1.1rem;
            color: #ff7eb3;
        }
        
        .vote-btn {
            background: #f0f0f0;
            color: #555;
            padding: 8px 18px;
            border-radius: 20px;
            font-weight: 600;
        }
        
        .vote-btn:hover {
            background: #ff7eb3;
            color: white;
        }
        
        .voted {
            background: #ff7eb3;
            color: white;
        }
        
        .sort-options {
            display: flex;
            justify-content: flex-end;
            margin-bottom: 20px;
            gap: 10px;
        }
        
        .sort-btn {
            background: white;
            color: #555;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
        }
        
        .sort-btn.active {
            background: #ff7eb3;
            color: white;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            color: #777;
            font-size: 0.9rem;
            border-top: 1px solid #eee;
            margin-top: 40px;
        }
        
        .empty-state {
            text-align: center;
            padding: 50px 20px;
            color: #aaa;
            grid-column: 1 / -1;
        }
        
        .empty-state i {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #ffd1dc;
        }
        
        @media (max-width: 768px) {
            .main-content {
                flex-direction: column;
            }
            
            .cp-list {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
            
            h1 {
                font-size: 2.2rem;
            }
        }
        
        .notification {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #4caf50;
            color: white;
            padding: 15px 25px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            gap: 10px;
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.5s;
            z-index: 1000;
        }
        
        .notification.show {
            transform: translateY(0);
            opacity: 1;
        }
        
        .notification.error {
            background: #f44336;
        }
        
        .notification.warning {
            background: #ff9800;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-heart"></i> CP投票站</h1>
            <p class="subtitle">上传你喜爱的CP，为你支持的CP投票！完全匿名，快来参与吧！</p>
        </header>
        
        <div class="main-content">
            <section class="upload-section">
                <h2 class="section-title"><i class="fas fa-cloud-upload-alt"></i> 上传新CP</h2>
                <form id="cp-form">
                    <div class="form-group">
                        <label for="cp-name">CP名称 *</label>
                        <input type="text" id="cp-name" placeholder="例如：张三 & 李四" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="cp-description">CP描述（可选）</label>
                        <textarea id="cp-description" rows="3" placeholder="描述这对CP的亮点、故事背景或你喜爱的原因..."></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label for="cp-image">CP图片 *</label>
                        <div class="file-upload" id="file-upload-area">
                            <i class="fas fa-images"></i>
                            <p>点击选择图片或拖拽图片到此处</p>
                            <p>支持 JPG, PNG 格式，最大 2MB</p>
                            <div id="file-name"></div>
                        </div>
                        <input type="file" id="cp-image" accept="image/*" style="display: none;">
                        <img id="preview-image" alt="图片预览">
                    </div>
                    
                    <button type="submit" class="btn submit-btn">
                        <i class="fas fa-heart-circle-plus"></i> 提交CP
                    </button>
                </form>
            </section>
            
            <section class="vote-section">
                <div class="sort-options">
                    <button class="btn sort-btn active" data-sort="votes">按票数排序</button>
                    <button class="btn sort-btn" data-sort="newest">按最新排序</button>
                    <button class="btn sort-btn" data-sort="clear" id="clear-storage" title="清理所有数据">
                        <i class="fas fa-trash"></i> 清理
                    </button>
                </div>
                
                <h2 class="section-title"><i class="fas fa-fire"></i> CP投票区</h2>
                
                <div class="cp-list" id="cp-list">
                    <!-- CP卡片将通过JavaScript动态生成 -->
                    <div class="empty-state" id="empty-state">
                        <i class="fas fa-heart-broken"></i>
                        <h3>暂无CP数据</h3>
                        <p>成为第一个上传CP的人吧！</p>
                    </div>
                </div>
            </section>
        </div>
        
        <footer>
            <p>CP投票站 &copy; 2023 | 完全匿名投票 | 所有上传内容由用户提供</p>
            <p>注意：请勿上传侵犯版权或违反法律法规的内容</p>
            <p>存储状态：<span id="storage-status">正在检测...</span></p>
        </footer>
    </div>
    
    <div class="notification" id="notification">
        <i class="fas fa-check-circle"></i>
        <span id="notification-text">操作成功！</span>
    </div>

    <script>
        // 模拟初始CP数据
        let cpData = [
            {
                id: 1,
                name: "星空与海洋",
                description: "一个代表无尽的探索，一个象征深邃的神秘，他们的相遇是宇宙最美的意外。",
                imageUrl: "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNTAwIiBoZWlnaHQ9IjMwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZGVmcz4KICAgIDxsaW5lYXJHcmFkaWVudCBpZD0iZ3JhZGllbnQiIHgxPSIwJSIgeTE9IjAlIiB4Mj0iMTAwJSIgeTI9IjEwMCUiPgogICAgICA8c3RvcCBvZmZzZXQ9IjAlIiBzdHlsZT0ic3RvcC1jb2xvcjojMDAzMzY2O3N0b3Atb3BhY2l0eToxIiAvPgogICAgICA8c3RvcCBvZmZzZXQ9IjUwJSIgc3R5bGU9InN0b3AtY29sb3I6IzAwMDMzMztzdG9wLW9wYWNpdHk6MSIgLz4KICAgICAgPHN0b3Agb2Zmc2V0PSIxMDAlIiBzdHlsZT0ic3RvcC1jb2xvcjojMDAwMDIwO3N0b3Atb3BhY2l0eToxIiAvPgogICAgPC9saW5lYXJHcmFkaWVudD4KICA8L2RlZnM+CiAgPHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgZmlsbD0idXJsKCNncmFkaWVudCkiIC8+CiAgPGNpcmNsZSBjeD0iMTAwIiBjeT0iODAiIHI9IjE1IiBmaWxsPSIjZmZmZiIgLz4KICA8Y2lyY2xlIGN4PSIyMDAiIGN5PSIxMjAiIHI9IjIwIiBmaWxsPSIjZmZmZiIgLz4KICA8Y2lyY2xlIGN4PSIzNTAiIGN5PSI2MCIgcj0iMTAiIGZpbGw9IiNmZmZmIiAvPgogIDxjaXJjbGUgY3g9IjQwMCIgY3k9IjE1MCIgcj0iMjUiIGZpbGw9IiNmZmZmIiAvPgo8L3N2Zz4K",
                votes: 42,
                createdAt: new Date(2023, 6, 15)
            },
            {
                id: 2,
                name: "咖啡与书籍",
                description: "一个带来清醒的活力，一个提供精神的滋养，他们是最完美的下午伴侣。",
                imageUrl: "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNTAwIiBoZWlnaHQ9IjMwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZGVmcz4KICAgIDxsaW5lYXJHcmFkaWVudCBpZD0iZ3JhZGllbnQiIHgxPSIwJSIgeTE9IjAlIiB4Mj0iMTAwJSIgeTI9IjEwMCUiPgogICAgICA8c3RvcCBvZmZzZXQ9IjAlIiBzdHlsZT0ic3RvcC1jb2xvcjojNkE0MzIyO3N0b3Atb3BhY2l0eToxIiAvPgogICAgICA8c3RvcCBvZmZzZXQ9IjUwJSIgc3R5bGU9InN0b3AtY29sb3I6IzRDMkIxNztzdG9wLW9wYWNpdHk6MSIgLz4KICAgICAgPHN0b3Agb2Zmc2V0PSIxMDAlIiBzdHlsZT0ic3RvcC1jb2xvcjojMzIyMTA5O3N0b3Atb3BhY2l0eToxIiAvPgogICAgPC9saW5lYXJHcmFkaWVudD4KICA8L2RlZnM+CiAgPHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgZmlsbD0idXJsKCNncmFkaWVudCkiIC8+CiAgPHJlY3QgeD0iMTAwIiB5PSI1MCIgd2lkdGg9IjMwMCIgaGVpZ2h0PSIyMDAiIHJ4PSIxMCIgZmlsbD0iIzMzMjIwMCIgc3R5bGU9ImZpbGwtb3BhY2l0eTowLjciIC8+CiAgPHJlY3QgeD0iMjAwIiB5PSI2MCIgd2lkdGg9IjE1MCIgaGVpZ2h0PSIxODAiIHJ4PSI4IiBmaWxsPSIjNjY0NDAwIiBzdHlsZT0iZmlsbC1vcGFjaXR5OjAuOCIgLz4KICA8Y2lyY2xlIGN4PSIxMjAiIGN5PSIxMDAiIHI9IjMwIiBmaWxsPSIjMzMyMjAwIiAvPgogIDxjaXJjbGUgY3g9IjEyMCIgY3k9IjEwMCIgcj0iMTgiIGZpbGw9IiM0QzJCMTciIC8+Cjwvc3ZnPgo=",
                votes: 38,
                createdAt: new Date(2023, 6, 18)
            },
            {
                id: 3,
                name: "夏雨与彩虹",
                description: "一个带来清凉的慰藉，一个呈现雨后的美丽，他们的结合是自然最浪漫的约定。",
                imageUrl: "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNTAwIiBoZWlnaHQ9IjMwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZGVmcz4KICAgIDxsaW5lYXJHcmFkaWVudCBpZD0iZ3JhZGllbnQiIHgxPSIwJSIgeTE9IjAlIiB4Mj0iMTAwJSIgeTI9IjEwMCUiPgogICAgICA8c3RvcCBvZmZzZXQ9IjAlIiBzdHlsZT0ic3RvcC1jb2xvcjojODZkMmZmO3N0b3Atb3BhY2l0eToxIiAvPgogICAgICA8c3RvcCBvZmZzZXQ9IjUwJSIgc3R5bGU9InN0b3AtY29sb3I6IzU5YjVmZjtzdG9wLW9wYWNpdHk6MSIgLz4KICAgICAgPHN0b3Agb2Zmc2V0PSIxMDAlIiBzdHlsZT0ic3RvcC1jb2xvcjojM2E5OWZmO3N0b3Atb3BhY2l0eToxIiAvPgogICAgPC9saW5lYXJHcmFkaWVudD4KICA8L2RlZnM+CiAgPHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgZmlsbD0idXJsKCNncmFkaWVudCkiIC8+CiAgPHBhdGggZD0iTTUwLDIwMCBMNDUwLDIwMCBMMzUwLDE1MCBMNDAwLDgwIEwzMDAsMTMwIEwyNTAsNTAgTDE1MCwxMDAgTDEwMCwxNTAgWiIgZmlsbD0idXJsKCNyYWluYm93KSIgLz4KICA8ZGVmcz4KICAgIDxsaW5lYXJHcmFkaWVudCBpZD0icmFpbmJvdyI+CiAgICAgIDxzdG9wIG9mZnNldD0iMCUiIHN0eWxlPSJzdG9wLWNvbG9yOiNmZjAwMDA7c3RvcC1vcGFjaXR5OjEiIC8+CiAgICAgIDxzdG9wIG9mZnNldD0iMTYlIiBzdHlsZT0ic3RvcC1jb2xvcjojZmY3ZjAwO3N0b3Atb3BhY2l0eToxIiAvPgogICAgICA8c3RvcCBvZmZzZXQ9IjMyJSIgc3R5bGU9InN0b3AtY29sb3I6I2ZmZmYwMDtzdG9wLW9wYWNpdHk6MSIgLz4KICAgICAgPHN0b3Agb2Zmc2V0PSI0OCUiIHN0eWxlPSJzdG9wLWNvbG9yOiMwMGZmMDA7c3RvcC1vcGFjaXR5OjEiIC8+CiAgICAgIDxzdG9wIG9mZnNldD0iNjQlIiBzdHlsZT0ic3RvcC1jb2xvcjojMDAwMGZmO3N0b3Atb3BhY2l0eToxIiAvPgogICAgICA8c3RvcCBvZmZzZXQ9IjgwJSIgc3R5bGU9InN0b3AtY29sb3I6IzRmMDBmZjtzdG9wLW9wYWNpdHk6MSIgLz4KICAgICAgPHN0b3Agb2Zmc2V0PSIxMDAlIiBzdHlsZT0ic3RvcC1jb2xvcjojZmYwMGZmO3N0b3Atb3BhY2l0eToxIiAvPgogICAgPC9saW5lYXJHcmFkaWVudD4KICA8L2RlZnM+Cjwvc3ZnPgo=",
                votes: 29,
                createdAt: new Date(2023, 6, 20)
            }
        ];

        // 从本地存储加载数据
        function loadData() {
            try {
                const savedData = localStorage.getItem('cpVoteData');
                if (savedData) {
                    const parsedData = JSON.parse(savedData);
                    // 检查数据格式是否正确
                    if (Array.isArray(parsedData)) {
                        cpData = parsedData;
                        // 将日期字符串转换回Date对象
                        cpData.forEach(cp => {
                            if (cp.createdAt) {
                                cp.createdAt = new Date(cp.createdAt);
                            }
                        });
                        console.log('从本地存储加载了', cpData.length, '个CP');
                    }
                }
            } catch (error) {
                console.error('加载数据失败:', error);
                showNotification('加载数据失败，使用默认数据', 'error');
            }
            updateStorageStatus();
        }

        // 保存数据到本地存储
        function saveData() {
            try {
                localStorage.setItem('cpVoteData', JSON.stringify(cpData));
                console.log('数据已保存到本地存储');
                updateStorageStatus();
                return true;
            } catch (error) {
                console.error('保存数据失败:', error);
                if (error.name === 'QuotaExceededError') {
                    showNotification('存储空间不足，请清理数据', 'error');
                    return false;
                }
                return false;
            }
        }

        // 更新存储状态显示
        function updateStorageStatus() {
            try {
                const statusElement = document.getElementById('storage-status');
                const data = localStorage.getItem('cpVoteData');
                if (data) {
                    const size = (data.length / 1024).toFixed(2);
                    const itemCount = cpData.length;
                    statusElement.textContent = `已存储 ${itemCount} 个CP，占用 ${size} KB`;
                    statusElement.style.color = size > 1000 ? '#ff9800' : '#4caf50';
                } else {
                    statusElement.textContent = '未存储数据';
                    statusElement.style.color = '#777';
                }
            } catch (error) {
                console.error('更新存储状态失败:', error);
            }
        }

        // 显示通知
        function showNotification(message, type = 'success') {
            const notification = document.getElementById('notification');
            const notificationText = document.getElementById('notification-text');
            const notificationIcon = notification.querySelector('i');
            
            notificationText.textContent = message;
            
            // 根据类型设置图标和颜色
            if (type === 'error') {
                notification.style.background = '#f44336';
                notificationIcon.className = 'fas fa-exclamation-circle';
            } else if (type === 'warning') {
                notification.style.background = '#ff9800';
                notificationIcon.className = 'fas fa-exclamation-triangle';
            } else {
                notification.style.background = '#4caf50';
                notificationIcon.className = 'fas fa-check-circle';
            }
            
            notification.classList.add('show');
            
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }

        // 渲染CP列表
        function renderCPList(sortBy = 'votes') {
            const cpListElement = document.getElementById('cp-list');
            const emptyState = document.getElementById('empty-state');
            
            // 如果数据为空，显示空状态
            if (cpData.length === 0) {
                emptyState.style.display = 'block';
                return;
            } else {
                emptyState.style.display = 'none';
            }
            
            // 排序数据
            let sortedData = [...cpData];
            if (sortBy === 'votes') {
                sortedData.sort((a, b) => b.votes - a.votes);
            } else if (sortBy === 'newest') {
                sortedData.sort((a, b) => b.createdAt - a.createdAt);
            }
            
            // 清空列表
            cpListElement.innerHTML = '';
            
            // 生成CP卡片
            sortedData.forEach(cp => {
                const cpCard = document.createElement('div');
                cpCard.className = 'cp-card';
                cpCard.innerHTML = `
                    <img src="${cp.imageUrl}" alt="${cp.name}" class="cp-image" loading="lazy">
                    <div class="cp-info">
                        <h3 class="cp-name">${cp.name}</h3>
                        <p class="cp-description">${cp.description}</p>
                        <div class="vote-info">
                            <div class="vote-count">${cp.votes} 票</div>
                            <button class="btn vote-btn" data-id="${cp.id}">
                                <i class="fas fa-heart"></i> 投票
                            </button>
                        </div>
                    </div>
                `;
                cpListElement.appendChild(cpCard);
            });
            
            // 添加投票事件监听器
            document.querySelectorAll('.vote-btn').forEach(button => {
                button.addEventListener('click', function() {
                    const cpId = parseInt(this.getAttribute('data-id'));
                    voteForCP(cpId);
                });
            });
        }

        // 投票功能
        function voteForCP(id) {
            const cpIndex = cpData.findIndex(cp => cp.id === id);
            if (cpIndex !== -1) {
                cpData[cpIndex].votes++;
                if (saveData()) {
                    renderCPList(document.querySelector('.sort-btn.active').getAttribute('data-sort'));
                    showNotification(`已为 "${cpData[cpIndex].name}" 投票！`);
                }
            }
        }

        // 处理表单提交
        document.getElementById('cp-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const cpName = document.getElementById('cp-name').value.trim();
            const cpDescription = document.getElementById('cp-description').value.trim();
            const cpImageInput = document.getElementById('cp-image');
            
            // 验证输入
            if (!cpName) {
                showNotification('请输入CP名称', 'warning');
                return;
            }
            
            if (!cpImageInput.files || cpImageInput.files.length === 0) {
                showNotification('请选择一张图片', 'warning');
                return;
            }
            
            // 检查文件大小
            const file = cpImageInput.files[0];
            if (file.size > 2 * 1024 * 1024) {
                showNotification('图片大小不能超过2MB', 'warning');
                return;
            }
            
            // 检查文件类型
            if (!file.type.startsWith('image/')) {
                showNotification('请选择图片文件', 'warning');
                return;
            }
            
            // 显示加载状态
            const submitBtn = this.querySelector('.submit-btn');
            const originalText = submitBtn.innerHTML;
            submitBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> 处理中...';
            submitBtn.disabled = true;
            
            // 使用FileReader将图片转换为Base64
            const reader = new FileReader();
            reader.onload = function(e) {
                const imageUrl = e.target.result; // 这是Base64字符串
                
                // 创建新的CP对象
                const newCP = {
                    id: cpData.length > 0 ? Math.max(...cpData.map(cp => cp.id)) + 1 : 1,
                    name: cpName,
                    description: cpDescription || '暂无描述',
                    imageUrl: imageUrl, // 存储Base64
                    votes: 0,
                    createdAt: new Date()
                };
                
                // 添加到数据数组
                cpData.push(newCP);
                
                if (saveData()) {
                    // 重置表单
                    document.getElementById('cp-form').reset();
                    document.getElementById('preview-image').style.display = 'none';
                    document.getElementById('file-name').textContent = '';
                    document.getElementById('preview-image').src = '';
                    
                    // 重新渲染列表
                    renderCPList(document.querySelector('.sort-btn.active').getAttribute('data-sort'));
                    
                    // 显示成功消息
                    showNotification(`CP "${cpName}" 上传成功！`);
                }
                
                // 恢复按钮状态
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
            };
            
            reader.onerror = function() {
                showNotification('图片读取失败，请重试', 'error');
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
            };
            
            reader.readAsDataURL(file); // 转换为Base64
        });

        // 文件上传处理
        const fileUploadArea = document.getElementById('file-upload-area');
        const fileInput = document.getElementById('cp-image');
        const fileName = document.getElementById('file-name');
        const previewImage = document.getElementById('preview-image');

        fileUploadArea.addEventListener('click', () => {
            fileInput.click();
        });

        fileUploadArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            fileUploadArea.style.borderColor = '#ff7eb3';
            fileUploadArea.style.backgroundColor = '#fff0f5';
        });

        fileUploadArea.addEventListener('dragleave', () => {
            fileUploadArea.style.borderColor = '#ffb3c6';
            fileUploadArea.style.backgroundColor = '#fff9fb';
        });

        fileUploadArea.addEventListener('drop', (e) => {
            e.preventDefault();
            fileUploadArea.style.borderColor = '#ffb3c6';
            fileUploadArea.style.backgroundColor = '#fff9fb';
            
            if (e.dataTransfer.files.length) {
                const file = e.dataTransfer.files[0];
                if (file.type.startsWith('image/')) {
                    // 创建一个新的FileList对象
                    const dataTransfer = new DataTransfer();
                    dataTransfer.items.add(file);
                    fileInput.files = dataTransfer.files;
                    handleFileSelection();
                } else {
                    showNotification('请选择图片文件', 'warning');
                }
            }
        });

        fileInput.addEventListener('change', handleFileSelection);

        function handleFileSelection() {
            if (fileInput.files.length > 0) {
                const file = fileInput.files[0];
                fileName.textContent = `已选择: ${file.name} (${(file.size / 1024).toFixed(1)} KB)`;
                
                // 显示图片预览
                const reader = new FileReader();
                reader.onload = function(e) {
                    previewImage.src = e.target.result;
                    previewImage.style.display = 'block';
                };
                reader.readAsDataURL(file);
            }
        }

        // 排序按钮处理
        document.querySelectorAll('.sort-btn').forEach(button => {
            button.addEventListener('click', function() {
                const sortType = this.getAttribute('data-sort');
                
                if (sortType === 'clear') {
                    // 清理数据
                    if (confirm('确定要清理所有CP数据吗？此操作不可恢复！')) {
                        localStorage.removeItem('cpVoteData');
                        cpData = [];
                        renderCPList('votes');
                        showNotification('所有数据已清理', 'warning');
                        updateStorageStatus();
                    }
                    return;
                }
                
                // 移除其他按钮的active类
                document.querySelectorAll('.sort-btn').forEach(btn => {
                    btn.classList.remove('active');
                });
                
                // 为当前按钮添加active类
                this.classList.add('active');
                
                // 重新渲染列表
                renderCPList(sortType);
            });
        });

        // 页面加载时初始化
        document.addEventListener('DOMContentLoaded', () => {
            loadData();
            renderCPList('votes');
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', (e) => {
                if (e.ctrlKey && e.key === 'Enter') {
                    document.getElementById('cp-form').dispatchEvent(new Event('submit'));
                }
            });
        });
    </script>
</body>
</html>
