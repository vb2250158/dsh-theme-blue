# DSH 0.2 compatibility

The maintained target is DSH 0.2.3-alpha.2 source Web on Windows x64, Core revision b071839b9a76fd23a581541d0f3b2b4184430831, Node 24.22.3, pnpm 11.28.5 and npm 11.12.1. The package also retains admission to the previously validated 0.2.2-rc.1 and 0.2.2-rc.5 while other computers upgrade. Settings glyphs require its public `settings.section.icon` slot. Other environments are not included in the maintenance test matrix. Source verification and formal installation are recorded separately by the maintenance task.

本维护版本面向 Windows x64 的 DSH 0.2.3-alpha.2 源码 Web，Core 提交为 b071839b9a76fd23a581541d0f3b2b4184430831，Node 24.22.3、pnpm 11.28.5、npm 11.12.1，为跨机升级保留已验收的 0.2.2-rc.1 与 0.2.2-rc.5 安装支持。导航图标使用公开的 `settings.section.icon` 插槽；源码验证与正式安装分别记录。

Declared DSH dependencies and browser injection packages match the current package inventory. Removed runtime and invariant packages are no longer declared.

Install the fixed commit reachable from the repository main branch through dsh plugin. The shared environment stores full commit ids; local source paths are not portable plugin pins.

The maintenance lockfile disables implicit peer installation. DSH supplies the declared peer packages; the repository includes the built browser artifact, so installing its fixed Git commit does not rebuild against a developer checkout.
