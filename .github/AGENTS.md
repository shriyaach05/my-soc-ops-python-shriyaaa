---
description: Workspace agent definitions and handoff guides for multi-agent development workflows
applyTo: "**"
---

## Development Checklist
- [ ] **Lint**: `uv run ruff check .`
- [ ] **Build**: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- [ ] **Test**: `uv run pytest`

# Soc Ops Agents

Specialized agents for development tasks with focused tools and handoffs.

## Available Agents

### Plan
Planning and requirements gathering.  
**Tools:** read, search, edit  
**Handoffs:** TDD Red, UI Review

### TDD Red
Write failing tests.  
**Tools:** read, edit, search, execute  
**Handoffs:** TDD Green

### TDD Green
Minimal implementation to pass tests.  
**Tools:** read, edit, search, execute  
**Handoffs:** TDD Refactor

### TDD Refactor
Code cleanup while keeping tests passing.  
**Tools:** read, edit, search, execute  
**Handoffs:** UI Review, Plan

### TDD Supervisor
Automated TDD workflow coordinator.  
**Tools:** read, edit, search, execute  
**Handoffs:** UI Review

### Quiz Master
Content creation and question management.  
**Tools:** read, edit, search  
**Handoffs:** Plan, UI Review

### UI Review
Frontend design and UX review.  
**Tools:** read, edit, search, view_image  
**Handoffs:** Plan, Pixel Jam

### Pixel Jam
Creative UI design and implementation.  
**Tools:** read, edit, search, view_image  
**Handoffs:** UI Review

## Workflow Examples

**New Feature:** Plan → TDD Red → TDD Green → TDD Refactor → UI Review  
**Content Updates:** Quiz Master → Plan → UI Review  
**UI Improvements:** Pixel Jam → UI Review

## Best Practices
- Use appropriate agent per task phase
- Follow handoff suggestions
- Run tests after TDD phases
- Use Plan for complex features
- Review UI changes with UI Review</content>
<parameter name="filePath">/workspaces/my-soc-ops-python-shriyaaa/.github/AGENTS.md