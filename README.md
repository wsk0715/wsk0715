<div align="center">

<img width="100%" alt="JEON - SRE · MLOps Engineer" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0A1F5C&amp;height=175&amp;section=header&amp;text=JEON&amp;fontSize=46&amp;fontColor=FFFFFF&amp;fontAlignY=38&amp;desc=SRE%20%C2%B7%20MLOps%20Engineer&amp;descSize=18&amp;descAlignY=62" />

<p>
업무 흐름과 데이터를 이해하고, 서비스에 맞는 인프라와 자동화를 설계합니다.<br />
장애 복구, 성능 개선, LLM 서빙까지 직접 운영하며 수치로 검증합니다.
</p>

<p>
  <a href="https://blog.abyssworks.dev"><img alt="Blog" src="https://img.shields.io/badge/Blog-blog.abyssworks.dev-0A1F5C?style=flat-square" /></a>
  <a href="mailto:inley@naver.com"><img alt="Email" src="https://img.shields.io/badge/Email-inley%40naver.com-334155?style=flat-square" /></a>
</p>

</div>

## Projects

<table>
  <thead>
    <tr>
      <th align="left" width="1000">
        <h3>지그재고 - 외식 매장 재고·발주 자동 추천 서비스</h3>
        <sub>Infra · SRE &nbsp;|&nbsp; SSAFY 15기 &nbsp;|&nbsp; 2026.10 - 2026.11</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>3-AZ 장애 주입 튜닝으로 복구 시간을 <b>7분 → 26초</b>로 단축 (쓰기 916건 무유실)</li>
          <li>테스트 컨테이너 공유와 DAG 병렬화로 백엔드 CI를 <b>9분 → 39초</b>로 단축</li>
          <li>PostgreSQL 트랜잭션 잠금 순서를 통일해 교착 장애를 해결</li>
        </ul>
        <code>AWS EC2</code> <code>Kubernetes</code> <code>CloudNativePG</code> <code>AWS SSM</code> <code>ESO</code> <code>GitLab CI</code>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th align="left" width="1000">
        <h3><a href="https://github.com/optimesai/mallo">MALLO</a> - 제조·물류 자연어 SQL 질의·재고 관리 플랫폼</h3>
        <sub>Backend · LLMOps &nbsp;|&nbsp; SSAFY 15기 &nbsp;|&nbsp; 2026.05 - 2026.06</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>단일 8GB GPU에서 vLLM 추론 지연을 <b>17초 → 2초</b>로 단축</li>
          <li>pgvector 하이브리드 RAG 도입으로 스키마 검색 재현율을 <b>63% → 91%</b>로 개선</li>
          <li>시맨틱 캐시 LLM Gateway 구축으로 쿼리 비용을 <b>39%</b> 절감</li>
        </ul>
        <code>Spring Boot 4</code> <code>vLLM</code> <code>MLflow</code> <code>pgvector</code> <code>FastAPI</code> <code>Prometheus</code>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th align="left" width="1000">
        <h3>숨길 - 혼잡도 예측 기반 대중교통 경로 탐색 서비스</h3>
        <sub>Backend · Infra &nbsp;|&nbsp; SSAFY 15기 우수상 &nbsp;|&nbsp; 2026.08 - 2026.09</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>인메모리 RAPTOR 엔진 전환으로 경로 탐색 응답을 <b>52초 → 1초</b>로 단축</li>
          <li>PostgreSQL 실행계획 튜닝으로 지하철 노선 누락 장애를 해결</li>
          <li>K8s CronJob과 폴백 계층을 구축해 예측 데이터 미갱신 장애를 해결</li>
        </ul>
        <code>Spring Boot</code> <code>Kubernetes</code> <code>Kustomize</code> <code>GitLab CI</code> <code>PostgreSQL</code>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th align="left" width="1000">
        <h3>분산 배달 서비스 - EKS·Terraform 기반 마이크로서비스 플랫폼</h3>
        <sub>Terraform IaC · Backend &nbsp;|&nbsp; 구름톤 딥다이브 &nbsp;|&nbsp; 2025.08 - 2025.11</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>Multi-AZ VPC·EKS·RDS 인프라를 Terraform IaC와 Argo CD로 자동화</li>
          <li>IAM 역할과 서브넷 태그를 수정해 ALB 미생성 장애를 해결</li>
          <li>비용·운영성 비교(ADR)로 AWS MSK 대신 EC2 Kafka 아키텍처를 채택</li>
        </ul>
        <code>AWS EKS</code> <code>Terraform</code> <code>Kustomize</code> <code>Argo CD</code> <code>Spring Boot</code> <code>Kafka</code>
      </td>
    </tr>
  </tbody>
</table>

## Personal

<table>
  <thead>
    <tr>
      <th align="left" width="1000">
        <h3><a href="https://github.com/abyss-works/pixel-fishing">Pixel Fishing</a> - 월 $0 자체 3노드 클러스터 운영 실시간 웹 게임</h3>
        <sub>Live Service · Ops &nbsp;|&nbsp; 2026.08 - Ongoing</sub>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>오픈 직후 몰린 <b>169만 건</b>의 요청을 <b>5xx 오류 없이</b> 처리</li>
          <li>Ingress와 서버의 Keep-Alive 타임아웃을 조정해 간헐적 502 장애를 해결</li>
          <li>쿼리·ORM 최적화로 핵심 API <b>p90 응답을 614ms → 222ms</b>로 단축</li>
          <li>Cloudflare R2 콜드 아카이빙 자동화로 DB 용량을 <b>61%</b> 절감</li>
        </ul>
        <code>Kubernetes</code> <code>CloudNativePG</code> <code>Argo CD</code> <code>Cloudflare R2</code> <code>Drizzle ORM</code> <code>TypeScript</code>
      </td>
    </tr>
  </tbody>
</table>

## Tech Stack

<table>
  <tr>
    <td align="right"><b>Infra &amp; Platform</b></td>
    <td>
      <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&amp;logo=amazonwebservices&amp;logoColor=white" />
      <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" />
      <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&amp;logo=terraform&amp;logoColor=white" />
      <img alt="Argo CD" src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&amp;logo=argo&amp;logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="right"><b>Observability &amp; LLMOps</b></td>
    <td>
      <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&amp;logo=prometheus&amp;logoColor=white" />
      <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&amp;logo=grafana&amp;logoColor=white" />
      <img alt="vLLM" src="https://img.shields.io/badge/vLLM-1C1917?style=flat-square" />
      <img alt="MLflow" src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&amp;logo=mlflow&amp;logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="right"><b>Backend &amp; Data</b></td>
    <td>
      <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" />
      <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" />
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" />
      <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&amp;logo=apachekafka&amp;logoColor=white" />
    </td>
  </tr>
</table>

## Contact

- Blog: [blog.abyssworks.dev](https://blog.abyssworks.dev)
- Email: [inley@naver.com](mailto:inley@naver.com)
