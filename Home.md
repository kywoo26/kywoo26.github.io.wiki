# 로컬작업

- nodejs 설치필요

```sh
git clone https://github.com/modelcontextprotocol/servers.git
cd servers/src/sequentialthinking

npm install

npm run build


# dist/index.js 생성 확인
```

위 레포를 통째로 압축해서 vdi로


# vdi 작업

- nodejs 설치필요
- 로컬에서 옮긴 zip파일 적당한 곳에 압축해제

cline에서
![image](https://github.com/user-attachments/assets/3ea66cc4-c47c-4360-bb16-c86fc9f5d409)

'\+'모양 옆에 메뉴 (MCP Servers)

![image](https://github.com/user-attachments/assets/d8b6c437-5a56-40fa-abd9-f8f153938ec9)

Edit Configuration


cline_mcp_settings.json 열리면
```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "node",
      "args": ["/path/to/../servers/src/sequentialthinking/dist/index.js"],
      "env": {}
    }
  }
}
```
위 복붙. 로컬에서 빌드한 index.js 위치 가리키도록 수정


cline 프롬프트에서 sequential thinking 사용하도록 지시


