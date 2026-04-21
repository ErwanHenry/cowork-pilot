# VM cleanup — cross-platform reference

## Diagnostic commands

### Linux / macOS (Cowork default)

```bash
# Overall disk usage
df -h /

# Top 20 largest directories in home
du -sh /home/*/ 2>/dev/null | sort -rh | head -20

# Claude Code transcripts (common culprit — can grow to multiple GB)
du -sh ~/.claude/projects/ 2>/dev/null
find ~/.claude/projects/ -name "*.jsonl" -size +100M 2>/dev/null

# Node modules (reinstallable)
find /home -name "node_modules" -type d -maxdepth 5 2>/dev/null | xargs du -sh 2>/dev/null | sort -rh

# Python caches
find /home -name "__pycache__" -type d 2>/dev/null | xargs du -sh 2>/dev/null | sort -rh

# Build artifacts
find /home -type d \( -name "dist" -o -name "build" -o -name ".next" -o -name ".nuxt" \) -maxdepth 5 2>/dev/null | xargs du -sh 2>/dev/null | sort -rh

# Git repos (check for uncommitted work before any cleanup)
find /home -name ".git" -type d -maxdepth 4 2>/dev/null | while read g; do
  repo=$(dirname "$g")
  status=$(cd "$repo" && git status --porcelain 2>/dev/null | head -1)
  if [ -n "$status" ]; then
    echo "UNCOMMITTED: $repo"
  fi
done
```

### Windows (PowerShell)

```powershell
# Disk usage
Get-PSDrive C | Select-Object Used, Free

# Largest folders
Get-ChildItem -Path $HOME -Directory | ForEach-Object {
    [PSCustomObject]@{Name=$_.Name; SizeMB=[math]::Round((Get-ChildItem $_.FullName -Recurse -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1MB, 1)}
} | Sort-Object SizeMB -Descending | Select-Object -First 20

# Claude transcripts
Get-ChildItem "$HOME\.claude\projects" -Recurse -Filter "*.jsonl" | Where-Object { $_.Length -gt 100MB }

# Node modules
Get-ChildItem -Path $HOME -Directory -Recurse -Filter "node_modules" -Depth 5 -ErrorAction SilentlyContinue
```

## Safe cleanup targets

These can be deleted without data loss (regenerated on next install/build):

| Target | Typical size | Risk | Recovery |
|---|---|---|---|
| `node_modules/` | 100MB-2GB per project | None | `npm install` |
| `__pycache__/` | 1-50MB | None | Auto-regenerated |
| `.pytest_cache/` | <10MB | None | Auto-regenerated |
| `dist/`, `build/`, `.next/` | 50-500MB | None | `npm run build` |
| `~/.claude/projects/*/session.jsonl` | 100MB-5GB+ | Transcript history | Non-recoverable but not critical |
| `/tmp/*` | Variable | None | Temp files |
| `.venv/` | 50-500MB | None | `python -m venv .venv && pip install -r requirements.txt` |
| `*.pyc` files | <10MB | None | Auto-regenerated |

## Quarantine pattern (recommended)

Instead of deleting directly, move to a quarantine folder first. If nothing breaks after 24h, delete the quarantine.

```bash
# Create quarantine
QUARANTINE="/tmp/quarantine-$(date +%Y%m%d)"
mkdir -p "$QUARANTINE"

# Move instead of delete
mv ./node_modules "$QUARANTINE/project-name-node_modules"

# After 24h, if nothing broke:
rm -rf "$QUARANTINE"
```

## Critical: never delete

- `.git/` directories (your version history)
- `PROJECT-CONTEXT.md` (your project memory)
- `sessions/` directories (your session logs)
- `.env` files (your secrets — these aren't in git)
- `DECISIONS.md`, `ARCHITECTURE.md` (your documentation)

## Claude Code transcript management

The biggest space consumer is often `~/.claude/projects/`. Each Claude Code session writes a JSONL file that can grow to gigabytes (every tool_use, tool_result, file read, and bash output is inlined).

**Aggressive cleanup (safe):**
```bash
# Delete transcripts older than 7 days and larger than 50MB
find ~/.claude/projects/ -name "*.jsonl" -mtime +7 -size +50M -delete

# Or delete all transcripts (you lose session history but nothing functional)
find ~/.claude/projects/ -name "*.jsonl" -delete
```

**Preventive measure:**
Add to your `.bashrc` or run periodically:
```bash
# Auto-cleanup Claude transcripts weekly
echo '0 3 * * 0 find ~/.claude/projects/ -name "*.jsonl" -mtime +7 -size +50M -delete' | crontab -
```

## Proactive monitoring

Set up a simple disk alert (add to crontab):
```bash
# Alert if disk usage exceeds 80%
USAGE=$(df / | awk 'NR==2{print $5}' | tr -d '%')
if [ "$USAGE" -gt 80 ]; then
  echo "WARNING: Disk usage at ${USAGE}%. Run VM cleanup."
fi
```
