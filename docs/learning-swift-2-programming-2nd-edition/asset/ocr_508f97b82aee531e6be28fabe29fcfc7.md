```
func tableView(tableView: UITableView,
	titleForHeaderInSection section: Int) -> String? {
	let sessionCount = StudySessionManager.sharedInstance.sessions.count
	var sessionsPlural = "s"
	if sessionCount == 1 {
		sessionsPlural = ""
	}
	return "\(sessionCount) study session\(sessionsPlural)"
}
```