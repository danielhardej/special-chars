# Special Characters in GitHub Actions Workflow Names 🧪

This repository tests how GitHub Actions handles special characters (specifically `+`) in workflow names when using `workflow_run` triggers.

## 🎯 Purpose

GitHub Actions `workflow_run` triggers can be sensitive to special characters in workflow names. This test suite verifies the behavior with and without special characters.

## 📁 Workflow Structure

### Parent Workflows
- **`parent_test.yml`** - Contains `+` in name: `"Parent Workflow+Test"`
- **`parent_normal.yml`** - Normal name: `"Parent Workflow Normal"`

### Child Workflows
- **`test_child.yml`** - Triggered by the `+` parent workflow
- **`normal_child.yml`** - Triggered by the normal parent workflow

## 🚀 How to Test

1. **Manual Trigger**: Go to Actions tab → Select a parent workflow → Click "Run workflow"
2. **Observe**: Check if the corresponding child workflow triggers automatically
3. **Compare**: Test both parent workflows to see the difference in behavior

## 🔍 What to Look For

- Does the child workflow trigger when the parent has special characters?
- Are there any differences in the `workflow_run` event data?
- Check the workflow logs for any parsing or matching issues

## 💡 Expected Behavior

The `workflow_run` trigger should work regardless of special characters in the workflow name, but this test suite helps verify that assumption.

---

*Use this setup to test other special characters by modifying the workflow names accordingly.* ✨
