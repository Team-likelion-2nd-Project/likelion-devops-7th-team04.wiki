# 🖥️ 프론트엔드 화면 명세서

본 문서는 **RAG 기반 챗봇 호텔 예약 서비스** 프론트엔드(React + react-router)의 화면 구조와 각 화면의
목적/구성요소/연동 API를 정리한 명세서입니다.

- 소스 위치: `frontend/src/`
- 라우팅 정의: `frontend/src/App.tsx`(고객), `frontend/src/admin/AdminApp.tsx`(관리자)
- 백엔드 연동 방식(REST 엔드포인트, gRPC 위임 구조)은 [gRPC 통신 명세서](MSA-gRPC-Spec)참고
- 프론트는 **고객용 SPA**와 **관리자 콘솔**로 완전히 분리되어 있으며, 관리자 콘솔은 `React.lazy`로 별도
  청크 분할되어 `/admin/*` 네임스페이스에서만 로드됩니다.