# Contributing

## Adding a New Formula

1. Fork this repository
2. Create a new formula file in `Formula/` directory:
   ```bash
   brew create https://github.com/user/repo/archive/v1.0.0.tar.gz
   ```
3. Edit the formula as needed
4. Submit a PR

## Formula Naming

- Use lowercase letters and dashes: `my-tool.rb`
- Class name should be CamelCase: `class MyTool < Formula`

## Testing

```bash
brew install ./Formula/my-tool.rb
brew test my-tool
```
