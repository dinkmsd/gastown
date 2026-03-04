## Hướng dẫn cài đặt và chạy Gas Town (gt) — Linux

### Phase 1: Cài đặt Prerequisites

```bash
# 1. Go 1.24+ — compiler để build gt
wget https://go.dev/dl/go1.25.6.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.25.6.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bashrc
source ~/.bashrc
go version                              # Expect: go1.25.6

# 2. Git 2.20+
sudo apt install -y git                 # Debian/Ubuntu
# sudo dnf install -y git               # Fedora/RHEL
git --version

# 3. Dolt (tuỳ chọn) — database backend cho beads issue tracking
#    Không có → gt vẫn chạy, convoy/beads tracking bị hạn chế
sudo bash -c 'curl -L https://github.com/dolthub/dolt/releases/latest/download/install.sh | bash'
dolt version                            # Expect: 1.82.4+

# 4. tmux 3.0+ (tuỳ chọn) — cần cho Full Stack Mode (daemon, auto-spawn agents)
#    Không có → dùng Minimal Mode, chạy agent thủ công
sudo apt install -y tmux                # Debian/Ubuntu
tmux -V

# 5. Node.js (tuỳ chọn) — nếu project cần JS/TS
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
node --version && npm --version
```

### Phase 2: Build gt từ source

```bash
# 6. Clone repo
git clone https://github.com/steveyegge/gastown.git
cd gastown

# 7. Tải dependencies + build
go mod download
go build -o gt ./cmd/gt

# 8. Cài vào PATH
cp gt ~/go/bin/gt
gt version                              # Expect: gt version 0.9.0
```

### Phase 3: Cài Beads CLI

```bash
# 9. Beads — issue tracker đi kèm gt
go install github.com/steveyegge/beads/cmd/bd@latest
bd version                              # Expect: 0.5x.x
```

### Phase 4: Cài Agent CLI

```bash
# 10a. Cursor Agent CLI
curl https://cursor.com/install -fsSL | bash
cursor-agent --version
cursor-agent login                      # Xác thực qua browser

# 10b. Hoặc Claude Code
# npm install -g @anthropic-ai/claude-code
# claude --version && claude login

# 10c. Hoặc Codex
# npm install -g @openai/codex
# codex --version
```

### Phase 5: Tạo Workspace (HQ)

```bash
# 11. Tạo workspace — thư mục gốc quản lý toàn bộ projects + agents
gt install ~/gt --shell

# 12. Chọn default agent
cd ~/gt
gt config default-agent cursor          # Hoặc: claude, codex, gemini

# 13. (Tuỳ chọn) Khởi tạo git cho HQ — track trạng thái workspace
gt git-init

# 14. Kiểm tra
gt status                               # Town info, services, rigs
gt config agent list                    # Liệt kê agent presets
```

### Phase 6: Thêm Project (Rig)

```bash
# 15a. Từ remote repo — gt clone + tạo cấu trúc rig
gt rig add myproject https://github.com/you/repo.git

# 15b. Hoặc adopt thư mục local có sẵn
mkdir -p ~/gt/todoapp && cd ~/gt/todoapp
git init && git commit --allow-empty -m "init"
cd ~/gt
gt rig add todoapp --adopt --force
# Lưu ý: tên rig không được chứa dấu gạch ngang (-)

# 16. Tạo crew workspace (bản clone riêng cho bạn làm việc)
gt crew add yourname --rig myproject

# 17. Kiểm tra
gt rig list                             # Liệt kê rigs
gt status                               # Trạng thái tổng quan
```

### Phase 7: Chạy Agent — Minimal Mode (không cần tmux)

```bash
# 18. Chạy agent trực tiếp trong thư mục rig
cd ~/gt/todoapp
cursor-agent -f                         # Interactive, auto-approve tools

# 19. Hoặc non-interactive với prompt
cursor-agent -f -p "Build a REST API with Express" --output-format text

# 20. Hooks tự động kích hoạt khi agent start:
#     sessionStart    → gt prime --hook       (load role context)
#     preCompact      → gt prime --hook       (refresh trước nén context)
#     beforeSubmitPrompt → gt mail check --inject (nhận messages)
#     preToolUse      → gt tap guard pr-workflow  (guard tạo PR)
#     stop            → gt costs record       (ghi nhận chi phí)
```

### Phase 8: Chạy Agent — Full Stack Mode (cần tmux)

```bash
# 21. Khởi động tất cả services
gt up                                   # Start daemon + dolt + agents

# 22. Tạo convoy (nhóm công việc) với bead IDs
bd create --title="Add login page" --type=task --priority=2
gt convoy create "Auth Feature" to-abc12 to-def34

# 23. Assign work cho agent — gt tự động spawn polecat worker
gt sling to-abc12 myproject

# 24. Hoặc dùng Mayor làm AI coordinator
gt mayor attach                         # Mở Mayor session
# Nói: "Build auth system with JWT for myproject"
# Mayor tự tạo convoy, spawn agents, phân việc

# 25. Detach khỏi Mayor (giữ chạy nền)
# Ctrl+B rồi D (tmux detach)
```

### Phase 9: Theo dõi Progress

```bash
# 26. Trạng thái tổng quan
gt status                               # Town, services, rigs, agents

# 27. Convoy tracking
gt convoy list                          # Danh sách convoys
gt convoy show                          # Chi tiết convoy hiện tại

# 28. Agent monitoring
gt agents                               # Agents đang chạy
gt trail                                # Activity log gần đây

# 29. Real-time TUI dashboard
gt feed                                 # Live activity feed
gt feed --problems                      # Hiển thị agents stuck/stalled

# 30. Web dashboard
gt dashboard --open                     # Browser tại localhost:8080

# 31. Beads (issue tracking)
bd ready                                # Issues sẵn sàng làm
bd list --status=open                   # Tất cả issues mở
bv --robot-triage                       # Graph analysis, ranked picks
```

### Phase 10: Bảo trì & Dọn dẹp

```bash
# 32. Health check
gt doctor                               # Chẩn đoán vấn đề
gt doctor --fix                         # Tự động sửa lỗi
gt doctor --verbose                     # Chi tiết

# 33. Cập nhật
go install github.com/steveyegge/gastown/cmd/gt@latest
go install github.com/steveyegge/beads/cmd/bd@latest
gt upgrade                              # Migration sau update

# 34. Dọn dẹp
gt cleanup                              # Xoá orphaned processes
gt prune-branches                       # Xoá branches polecat cũ
gt compact                              # Dọn expired wisps

# 35. Dừng services
gt down                                 # Dừng tất cả services
gt shutdown                             # Shutdown + cleanup đầy đủ

# 36. Gỡ cài đặt (cẩn thận!)
rm "$(which gt)" "$(which bd)"          # Xoá binaries
rm -rf ~/gt                             # Xoá workspace (mất hết data)
```

---

### Cheat Sheet — 10 lệnh hay dùng nhất

```bash
gt install ~/gt --shell                 # Tạo workspace
gt config default-agent cursor          # Chọn agent
gt rig add myproject <git-url>          # Thêm project
gt up                                   # Start services
gt mayor attach                         # Mở Mayor (AI coordinator)
gt sling <bead-id> <rig>                # Giao việc cho agent
gt convoy list                          # Xem tiến độ
gt feed                                 # Live monitoring
gt doctor --fix                         # Sửa lỗi tự động
gt down                                 # Dừng mọi thứ
```