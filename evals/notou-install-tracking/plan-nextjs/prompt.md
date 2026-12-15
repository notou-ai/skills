---

tags: [notou-install-tracking]
runs: 1
max_turns: 10
allowed_tools: [Skill, Read, Glob, Grep]
---

Plan how to add Notou AI tracking (pageviews and AI crawler capture) to this Next.js app. Do not change files yet.

app/layout.tsx:

```tsx
export default function RootLayout({
	children,
}: {
	children: React.ReactNode;
}) {
	return (
		<html lang="en">
			<body>{children}</body>
		</html>
	);
}
```
