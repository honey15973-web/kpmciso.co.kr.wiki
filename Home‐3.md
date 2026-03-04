import React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, doc, setDoc, collection, onSnapshot } from 'firebase/firestore';
import { 
  FolderOpen, FileText, CheckCircle, Circle, Clock, Download, Upload, 
  Save, BarChart, ChevronRight, ShieldCheck, FileDown, Search, Plus, 
  X, History, Bold, Italic, Heading, List as ListIcon, Lightbulb, 
  MessageSquare, Users, Building, Key, LogOut, ArrowLeft, Settings, 
  User, Lock, Sparkles, Wand2, Loader2
} from 'lucide-react';

// =====================================================================
// 🚨 [필수 변경 사항] 실제 서버 배포 시 본인의 Firebase 설정으로 교체하세요.
// =====================================================================
const getFirebaseConfig = () => {
  if (typeof __firebase_config !== 'undefined' && __firebase_config) {
    return JSON.parse(__firebase_config);
  }
  return {
    // 여기에 본인의 Firebase Config 객체를 붙여넣으세요.
    // apiKey: "AIzaSyB...",
    // authDomain: "your-project.firebaseapp.com",
    // projectId: "your-project",
    // ...
  };
};

const firebaseConfig = getFirebaseConfig();
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

// 프로젝트 식별자 (Canvas 환경 변수 호환, 없을 경우 기본값)
const rawAppId = typeof __app_id !== 'undefined' ? __app_id : 'iso45001-kpmc-system';
// Firebase 경로(segment) 인식 오류를 방지하기 위해 슬래시 등 특수문자를 하이픈(-)으로 치환합니다.
const appId = rawAppId.replace(/[^a-zA-Z0-9_-]/g, '-');

// KPMC 로고 컴포넌트
const KpmcLogo = () => (
  <div className="flex items-center select-none bg-white px-3 py-1.5 rounded-md border border-slate-200 shadow-sm">
    <span className="text-[#4DB6AC] font-black text-2xl tracking-tighter">K</span>
    <span className="text-slate-800 font-black text-2xl tracking-tighter">PMC</span>
  </div>
);

// ISO 45001 필수 문서화 정보 (초기 데이터)
const initialIsoData = [
  {
    id: '4',
    title: '4. 조직의 상황 (Context)',
    documents: [
      { id: '4.3', title: '안전보건경영시스템의 적용범위', content: '', status: 'not_started', requirements: '조직의 활동, 제품, 서비스 및 관련 시설을 포함한 시스템 적용범위 명시', example: '### 1. 목적\n본 문서는 당사의 안전보건경영시스템(OH&SMS)이 적용되는 범위와 경계를 명확히 규정함을 목적으로 한다.\n\n### 2. 적용 범위\n당사의 모든 사업장, 제품 생산, 서비스 제공 활동 및 관련 부대시설에 적용된다.\n- 사업장 위치: [본사/공장 주소 입력]\n- 적용 활동: [주요 생산품 또는 서비스 명 입력]의 설계, 개발, 생산 및 부가 서비스\n- 제외 대상: 당사의 물리적 통제 범위를 벗어난 외부 협력업체 구역', feedback: 'KPMC 코멘트: 적용 범위 작성 시, 본사와 공장 외에 외주 창고가 있다면 반드시 포함하여 기재해 주시기 바랍니다.' },
    ]
  },
  {
    id: '5',
    title: '5. 리더십 및 근로자 참여 (Leadership)',
    documents: [
      { id: '5.2', title: '안전보건 방침', content: '', status: 'not_started', requirements: '안전하고 건강한 작업조건 제공을 위한 경영진의 의지 표명', example: '## [회사명] 안전보건 방침\n\n㈜[회사명]은 인간존중의 이념을 바탕으로 모든 근로자와 이해관계자의 생명과 건강을 보호하는 것을 기업 경영의 최우선 가치로 삼는다. 이를 위해 다음과 같이 안전보건 방침을 선언하고 적극 실천한다.\n\n1. **안전보건 경영 최우선**: 모든 경영활동에서 안전과 보건을 최우선으로 고려한다.\n2. **법규 준수**: 안전보건 관계 법령 및 조직이 동의한 기타 요구사항을 엄격히 준수한다.\n3. **위해위험요인 제거**: 잠재된 유해·위험요인을 사전에 파악하고 지속 개선한다.\n\n[년도]년 [월]일\n㈜[회사명] 대표이사 [이름] (서명)' },
      { id: '5.3', title: '조직의 역할, 책임 및 권한', content: '', status: 'not_started', requirements: '시스템 내 각 인원의 역할, 책임, 권한에 대한 할당 및 문서화', example: '### 1. 대표이사 (최고경영자)\n- 안전보건경영시스템의 전반적인 책임과 권한\n- 운영 자원(인력, 예산 등) 제공\n\n### 2. 안전보건 관리책임자 (공장장 등)\n- 시스템의 수립, 실행 및 유지 관리\n- 안전보건 성과에 대한 경영검토 보고' },
    ]
  },
  {
    id: '6',
    title: '6. 기획 (Planning)',
    documents: [
      { id: '6.1.1', title: '리스크 및 기회', content: '', status: 'not_started', requirements: '파악된 리스크 및 기회, 이를 다루기 위한 조치 계획', example: 'KPMC 작성 예시:\n- 리스크 1: 고소작업 증가에 따른 추락 위험 (대책: 스마트 안전고리 도입)\n- 기회 1: 안전보건관리체계 인증에 따른 기업 신뢰도 상승' },
      { id: '6.1.2', title: '위험성 평가 방법론 및 기준', content: '', status: 'not_started', requirements: '유해위험요인 파악 및 위험성 평가를 위한 기준과 방법', example: 'KPMC 제공: 위험성평가는 빈도(가능성)와 강도(중대성)를 5x5 매트릭스로 평가하며 10점 이상의 위험은 수용 불가한 위험(Unacceptable Risk)으로 분류하여 즉시 조치한다.' },
      { id: '6.1.3', title: '법적 및 기타 요구사항', content: '', status: 'not_started', requirements: '적용되는 안전보건 관련 법규 및 요구사항 파악 목록', example: 'KPMC 가이드: \n1. 산업안전보건법 관련 조항\n2. 중대재해처벌법 및 시행령\n3. 소방기본법 등' },
      { id: '6.2.2', title: '안전보건 목표 및 달성 계획', content: '', status: 'not_started', requirements: '측정 가능한 안전보건 목표 및 구체적인 실행 계획', example: 'KPMC 템플릿: \n- KPI 1: 재해율 0.05% 이하 달성\n- KPI 2: 아차사고 발굴률 전년 대비 15% 향상' },
    ]
  },
  {
    id: '7',
    title: '7. 지원 (Support)',
    documents: [
      { id: '7.2', title: '적격성 증거 (교육훈련 기록)', content: '', status: 'not_started', requirements: '근로자의 안전보건 역량, 교육, 훈련, 경험에 대한 기록', example: 'KPMC 예시: 연간 교육훈련 계획서 요약 및 법정의무교육(정기안전보건교육, 특별교육) 이수 현황표 등.' },
      { id: '7.4', title: '의사소통 기록', content: '', status: 'not_started', requirements: '내부 및 외부 의사소통 절차 및 주요 의사소통 증빙', example: 'KPMC 예시: 매월 1회 노사협의체 회의록 첨부 양식 및 근로자 건의함 관리 대장.' },
    ]
  },
  {
    id: '8',
    title: '8. 운용 (Operation)',
    documents: [
      { id: '8.1', title: '운용 기획 및 관리 기준', content: '', status: 'not_started', requirements: '안전한 작업 수행을 위한 프로세스 및 운용 기준 설정', example: 'KPMC 템플릿: 도급업체 안전보건 관리지침\n1. 적격 수급인 선정 절차\n2. 도급 작업 안전관리 기준 및 패널티' },
      { id: '8.2', title: '비상사태 대비 및 대응 프로세스', content: '', status: 'not_started', requirements: '잠재적 비상사태 대응 절차 및 모의훈련 계획/결과', example: 'KPMC 가이드: \n[시나리오 1] 제조라인 A구역 화재 발생\n- 대피 경로도\n- 소방서 연락망\n- 자위소방대 역할 분담표' },
    ]
  },
  {
    id: '9',
    title: '9. 성과 평가 (Performance Evaluation)',
    documents: [
      { id: '9.1.1', title: '모니터링, 측정, 분석 및 평가 결과', content: '', status: 'not_started', requirements: '안전보건 성과 측정 지표 및 분석 결과, 장비 교정 기록', example: 'KPMC 예시: 반기별 작업환경측정 결과 및 안전설비(환풍기, 가스탐지기) 월간 점검 체크리스트' },
      { id: '9.1.2', title: '준수평가 결과', content: '', status: 'not_started', requirements: '법적 및 기타 요구사항 준수 여부 정기 평가 결과', example: 'KPMC 체크리스트: \n- 조항 38조 (안전조치): 이행 완료 (100%)\n- 조항 114조 (물질안전보건자료의 게시): 보완 필요 (80%)' },
      { id: '9.2.2', title: '내부심사 프로그램 및 결과', content: '', status: 'not_started', requirements: '내부심사 계획, 심사원 적격성, 심사 결과 보고서', example: 'KPMC 템플릿: \n- 심사 일자: 202X년 X월 X일\n- 심사원: OOO 심사원\n- 발견사항(CAR): 보호구 미착용 1건 (시정조치 요망)' },
      { id: '9.3', title: '경영검토 결과', content: '', status: 'not_started', requirements: '최고경영자의 시스템 적합성, 충족성, 유효성 검토 회의록', example: 'KPMC 예시: 전년도 사고 및 아차사고 동향 분석, 경영검토 지시사항 기록 템플릿' },
    ]
  },
  {
    id: '10',
    title: '10. 개선 (Improvement)',
    documents: [
      { id: '10.2.a', title: '사건 및 부적합성, 시정조치 내용', content: '', status: 'not_started', requirements: '사고/아차사고 조사 결과 및 발생한 부적합 사항 기록', example: 'KPMC 제공: 5Why 기법을 활용한 근본원인 조사표 및 부적합 보고서(NCR) 서식' },
      { id: '10.2.b', title: '시정조치 결과 및 효과성 평가', content: '', status: 'not_started', requirements: '취해진 조치의 결과 및 재발방지 효과에 대한 검증', example: 'KPMC 템플릿: 조치 후 3개월 모니터링 경과보고. 재발 없으므로 해당 시정조치 종결(Close).' },
      { id: '10.3', title: '지속적 개선 증거', content: '', status: 'not_started', requirements: '안전보건 성과 향상을 위한 지속적 개선 활동 결과', example: 'KPMC 작성 예시: 사업장 안전 개선 제안(Smart Safety) 우수사례 및 포상 내역 증빙' },
    ]
  }
];

export default function App() {
  // 인증 및 라우팅 상태
  const [appMode, setAppMode] = useState('login'); // 'login', 'admin', 'system'
  const [isAdmin, setIsAdmin] = useState(false);
  const [currentCompany, setCurrentCompany] = useState(null);
  
  // 데이터 상태
  const [user, setUser] = useState(null);
  const [companies, setCompanies] = useState([]);
  const [systemData, setSystemData] = useState(initialIsoData);
  
  // UI 컨트롤 상태
  const [activeClauseId, setActiveClauseId] = useState(initialIsoData[0].id);
  const [activeDocId, setActiveDocId] = useState(initialIsoData[0].documents[0].id);
  const [toastMessage, setToastMessage] = useState(null);
  const [viewMode, setViewMode] = useState('editor'); // 'editor', 'dashboard'
  const [searchQuery, setSearchQuery] = useState('');
  const [isAddModalOpen, setIsAddModalOpen] = useState(false);
  const [targetClauseId, setTargetClauseId] = useState('');
  const [newDoc, setNewDoc] = useState({ id: '', title: '', requirements: '' });
  const [isSyncing, setIsSyncing] = useState(false);
  const [isAILoading, setIsAILoading] = useState(false);
  
  // 로그인용 임시 폼 상태
  const [loginCode, setLoginCode] = useState('');
  const [newCompanyName, setNewCompanyName] = useState('');

  // 관리자 로그인 및 설정용 상태
  const [adminIdInput, setAdminIdInput] = useState('');
  const [adminPwInput, setAdminPwInput] = useState('');
  const [adminConfig, setAdminConfig] = useState(null);
  const [isSettingsModalOpen, setIsSettingsModalOpen] = useState(false);
  const [editAdminId, setEditAdminId] = useState('');
  const [editAdminPw, setEditAdminPw] = useState('');

  const getCurrentDate = () => new Date().toISOString().slice(0, 10);

  // 1. Firebase 인증 초기화
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("인증 실패:", error);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // 2. 관리자용 전체 고객사 목록 실시간 구독
  useEffect(() => {
    if (!user) return;
    const compRef = collection(db, 'artifacts', appId, 'public', 'data', 'companies');
    const unsubscribe = onSnapshot(compRef, (snap) => {
      const compData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
      setCompanies(compData);
    }, (error) => console.error("고객사 목록 구독 오류:", error));
    
    return () => unsubscribe();
  }, [user]);

  // 관리자 계정 정보 실시간 구독 및 초기화
  useEffect(() => {
    if (!user) return;
    const configRef = doc(db, 'artifacts', appId, 'public', 'data', 'config', 'admin_settings');
    const unsubscribe = onSnapshot(configRef, (docSnap) => {
      if (docSnap.exists()) {
        setAdminConfig(docSnap.data());
      } else {
        const defaultConfig = { adminId: 'admin', adminPw: 'kpmc1234' };
        setDoc(configRef, defaultConfig);
        setAdminConfig(defaultConfig);
      }
    }, (error) => console.error("관리자 설정 구독 오류:", error));
    
    return () => unsubscribe();
  }, [user]);

  // 3. 특정 고객사의 ISO 시스템 데이터 실시간 구독
  useEffect(() => {
    if (!user || !currentCompany) return;
    
    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'company_data', currentCompany.id);
    const unsubscribe = onSnapshot(docRef, (docSnap) => {
      if (docSnap.exists()) {
        setSystemData(docSnap.data().systemData);
      } else {
        setSystemData(initialIsoData);
      }
    }, (error) => {
      console.error("Firestore 구독 오류:", error);
      showToast('고객사 데이터를 불러오는 중 오류가 발생했습니다.');
    });
    
    return () => unsubscribe();
  }, [user, currentCompany]);

  const showToast = (message) => {
    setToastMessage(message);
    setTimeout(() => setToastMessage(null), 3000);
  };

  // KPMC 관리자 로그인 처리
  const handleAdminLogin = () => {
    if (!adminConfig) {
      showToast('서버 설정을 불러오는 중입니다. 잠시 후 다시 시도해주세요.');
      return;
    }
    if (adminIdInput === adminConfig.adminId && adminPwInput === adminConfig.adminPw) {
      setIsAdmin(true);
      setAppMode('admin');
      setAdminIdInput('');
      setAdminPwInput('');
      showToast('관리자 포털에 접속했습니다.');
    } else {
      showToast('아이디 또는 비밀번호가 일치하지 않습니다.');
    }
  };

  // KPMC 관리자 계정 정보 변경
  const handleUpdateAdminConfig = async () => {
    if (!editAdminId.trim() || !editAdminPw.trim()) {
      return showToast('아이디와 비밀번호를 모두 입력해주세요.');
    }
    try {
      const configRef = doc(db, 'artifacts', appId, 'public', 'data', 'config', 'admin_settings');
      await setDoc(configRef, { adminId: editAdminId, adminPw: editAdminPw });
      setIsSettingsModalOpen(false);
      showToast('관리자 계정 정보가 성공적으로 변경되었습니다.');
    } catch (e) {
      console.error(e);
      showToast('계정 정보 변경 중 오류가 발생했습니다.');
    }
  };

  // 고객사 접속 코드 로그인 처리
  const handleClientLogin = () => {
    if (!loginCode.trim()) {
      showToast('접속 코드를 입력해주세요.');
      return;
    }
    const comp = companies.find(c => c.code === loginCode.trim());
    if (comp) {
      setCurrentCompany(comp);
      setIsAdmin(false);
      setAppMode('system');
      showToast(`${comp.name} 시스템에 접속했습니다.`);
    } else {
      showToast('유효하지 않은 고객사 코드입니다.');
    }
  };

  // 로그아웃 처리
  const handleLogout = () => {
    setCurrentCompany(null);
    setIsAdmin(false);
    setAppMode('login');
    setLoginCode('');
  };

  // KPMC: 신규 고객사 등록
  const handleAddCompany = async () => {
    if (!user) return showToast('서버 연결을 확인해주세요.');
    if (!newCompanyName.trim()) return showToast('고객사명을 입력해주세요.');
    
    const code = Math.floor(100000 + Math.random() * 900000).toString();
    
    try {
      const newRef = doc(collection(db, 'artifacts', appId, 'public', 'data', 'companies'));
      await setDoc(newRef, { 
        name: newCompanyName, 
        code: code, 
        createdAt: getCurrentDate() 
      });
      setNewCompanyName('');
      showToast(`${newCompanyName} 고객사가 등록되었습니다.`);
    } catch (e) {
      showToast('등록 중 오류가 발생했습니다.');
      console.error(e);
    }
  };

  // 문서 변경 핸들러
  const handleDocumentChange = (clauseId, docId, field, value) => {
    const newData = systemData.map(clause => {
      if (clause.id === clauseId) {
        return {
          ...clause,
          documents: clause.documents.map(doc => {
            if (doc.id === docId) {
              return { ...doc, [field]: value };
            }
            return doc;
          })
        };
      }
      return clause;
    });
    setSystemData(newData);
  };

  // 서버에 데이터 동기화
  const saveToServer = async () => {
    if (!user || !currentCompany) {
      showToast('서버에 연결되어 있지 않습니다.');
      return;
    }
    setIsSyncing(true);
    try {
      const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'company_data', currentCompany.id);
      await setDoc(docRef, { systemData });
      showToast('서버에 성공적으로 동기화되었습니다.');
    } catch (error) {
      console.error("저장 오류:", error);
      showToast('서버 저장 중 오류가 발생했습니다.');
    } finally {
      setIsSyncing(false);
    }
  };

  // JSON 내보내기
  const exportDataJson = () => {
    const dataStr = JSON.stringify(systemData, null, 2);
    const dataUri = 'data:application/json;charset=utf-8,' + encodeURIComponent(dataStr);
    const exportFileDefaultName = `${currentCompany.name}_ISO45001_${getCurrentDate()}.json`;
    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
    showToast('JSON 데이터가 내보내졌습니다.');
  };

  // 텍스트 리포트 내보내기
  const exportDataReport = () => {
    let reportText = "=========================================\n";
    reportText += `   [${currentCompany.name}] ISO 45001 안전보건경영시스템 문서화\n`;
    reportText += "=========================================\n\n";

    systemData.forEach(clause => {
      reportText += `[ ${clause.title} ]\n\n`;
      clause.documents.forEach(doc => {
        const statusText = doc.status === 'completed' || doc.status === 'approved' ? '승인완료' : doc.status === 'review' ? '검토중' : '작성전';
        reportText += `▶ 문서명: ${doc.title} (조항 ${doc.id}) - [${statusText}]\n`;
        reportText += `▶ 요구사항: ${doc.requirements}\n`;
        reportText += `-----------------------------------------\n`;
        reportText += `${doc.content ? doc.content : '내용이 없습니다.'}\n\n`;
      });
      reportText += "\n";
    });

    const dataUri = 'data:text/plain;charset=utf-8,' + encodeURIComponent(reportText);
    const exportFileDefaultName = `${currentCompany.name}_ISO45001_Report_${getCurrentDate()}.txt`;
    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
    showToast('리포트 문서가 내보내졌습니다.');
  };

  // 자율 문서 추가
  const handleAddDocument = () => {
    if (!newDoc.id || !newDoc.title) return showToast('문서 번호와 제목을 입력해주세요.');
    const newData = systemData.map(clause => {
      if (clause.id === targetClauseId) {
        return {
          ...clause,
          documents: [...clause.documents, { 
            ...newDoc, content: '', status: 'draft', version: '1.0', lastModified: getCurrentDate(),
            example: 'KPMC 예시: 새로 추가된 규정 또는 절차서에 맞는 내용을 이 영역에 기입하십시오.'
          }]
        };
      }
      return clause;
    });
    setSystemData(newData);
    setIsAddModalOpen(false);
    setNewDoc({ id: '', title: '', requirements: '' });
    setActiveClauseId(targetClauseId);
    setActiveDocId(newDoc.id);
    setViewMode('editor');
    showToast('새로운 문서가 추가되었습니다.');
  };

  const insertMarkdown = (prefix, suffix = '') => {
    const textarea = document.getElementById('document-editor');
    if (!textarea) return;
    const start = textarea.selectionStart;
    const end = textarea.selectionEnd;
    const activeDoc = systemData.find(c => c.id === activeClauseId)?.documents.find(d => d.id === activeDocId);
    const text = activeDoc?.content || '';
    const before = text.substring(0, start);
    const selected = text.substring(start, end);
    const after = text.substring(end);
    const newText = before + prefix + selected + suffix + after;
    handleDocumentChange(activeClauseId, activeDocId, 'content', newText);
    setTimeout(() => {
      textarea.focus();
      textarea.setSelectionRange(start + prefix.length, end + prefix.length);
    }, 0);
  };

  const handleLoadExample = () => {
    const activeDoc = systemData.find(c => c.id === activeClauseId)?.documents.find(d => d.id === activeDocId);
    if (!activeDoc?.example) return showToast('해당 조항의 KPMC 예시 문서가 준비되지 않았습니다.');
    if (activeDoc.content.trim() !== '') {
      if (!window.confirm('기존 작성된 내용이 삭제되고 KPMC 예시 템플릿으로 덮어쓰기 됩니다. 계속하시겠습니까?')) return;
    }
    handleDocumentChange(activeClauseId, activeDocId, 'content', activeDoc.example);
    handleDocumentChange(activeClauseId, activeDocId, 'status', 'in_progress');
    showToast('KPMC 컨설팅 템플릿이 적용되었습니다.');
  };

  // 검색 필터링
  const filteredData = systemData.map(clause => {
    if (!searchQuery) return clause;
    const query = searchQuery.toLowerCase();
    const isClauseMatch = clause.title.toLowerCase().includes(query);
    const filteredDocs = clause.documents.filter(doc => 
      doc.title.toLowerCase().includes(query) || doc.id.toLowerCase().includes(query) ||
      (doc.content && doc.content.toLowerCase().includes(query)) ||
      (doc.requirements && doc.requirements.toLowerCase().includes(query))
    );
    if (isClauseMatch || filteredDocs.length > 0) {
      return { ...clause, documents: isClauseMatch && filteredDocs.length === 0 ? clause.documents : filteredDocs };
    }
    return null;
  }).filter(Boolean);

  const getStatusIcon = (status) => {
    switch (status) {
      case 'completed':
      case 'approved': return <CheckCircle className="w-4 h-4 text-emerald-500" />;
      case 'in_progress':
      case 'review': return <Clock className="w-4 h-4 text-amber-500" />;
      default: return <Circle className="w-4 h-4 text-slate-300" />;
    }
  };

  const getStatusText = (status) => {
    switch (status) {
      case 'completed':
      case 'approved': return '승인/배포 완료';
      case 'in_progress':
      case 'review': return '검토 중';
      default: return '초안 작성/대기';
    }
  };

  // --- Gemini API 호출 함수 ---
  const generateAIText = async (prompt, systemInstruction) => {
    // 🚨 실제 배포 시 본인의 구글 Gemini API Key를 입력하세요.
    const apiKey = ""; 
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
    const payload = {
      contents: [{ parts: [{ text: prompt }] }],
      systemInstruction: { parts: [{ text: systemInstruction }] }
    };

    let retries = 5;
    let delay = 1000;

    for (let i = 0; i < retries; i++) {
      try {
        const response = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const result = await response.json();
        return result.candidates?.[0]?.content?.parts?.[0]?.text;
      } catch (e) {
        if (i === retries - 1) {
          console.error("Gemini API 호출 최종 실패:", e);
          throw e;
        }
        await new Promise(res => setTimeout(res, delay));
        delay *= 2;
      }
    }
  };

  // AI 기능 1: 공식 문서 초안 작성
  const handleAIDraftGeneration = async (activeDoc) => {
    if (activeDoc.content.trim() !== '') {
      if (!window.confirm('기존 작성된 내용 아래에 AI 초안이 추가됩니다. 계속하시겠습니까?')) return;
    }

    setIsAILoading(true);
    showToast('AI가 문서를 작성 중입니다. 잠시만 기다려주세요...');
    
    const sysInstruction = `당신은 세계 최고의 ISO 45001 전문 컨설턴트입니다. 주어지는 요구사항과 회사명을 바탕으로, 실제 심사에 통과할 수 있는 수준의 매우 전문적이고 구체적인 안전보건경영시스템 규정/매뉴얼 초안을 작성해주세요. 마크다운(Markdown) 형식을 사용하여 목적, 적용범위, 책임과 권한, 세부 절차 등을 구조화하여 작성해야 합니다.`;
    const prompt = `회사명: ${currentCompany?.name || '당사'}\n조항 번호 및 제목: ${activeDoc.id} ${activeDoc.title}\n필수 요구사항: ${activeDoc.requirements}\n\n이 요구사항을 충족하는 공식 문서 초안을 작성해주세요.`;

    try {
      const generatedText = await generateAIText(prompt, sysInstruction);
      if (generatedText) {
        const newContent = activeDoc.content ? `${activeDoc.content}\n\n---\n\n${generatedText}` : generatedText;
        handleDocumentChange(activeClauseId, activeDocId, 'content', newContent);
        handleDocumentChange(activeClauseId, activeDocId, 'status', 'in_progress');
        showToast('✨ AI 문서 초안 작성이 완료되었습니다!');
      } else {
        showToast('API Key가 없거나, AI 응답을 받아오지 못했습니다.');
      }
    } catch (error) {
      showToast('AI 생성 중 오류가 발생했습니다. (API Key 확인)');
    } finally {
      setIsAILoading(false);
    }
  };

  // AI 기능 2: 적합성 검토 및 피드백
  const handleAIComplianceCheck = async (activeDoc) => {
    if (!activeDoc.content || activeDoc.content.trim() === '') {
      showToast('검토할 문서 내용이 없습니다. 먼저 내용을 작성해주세요.');
      return;
    }

    setIsAILoading(true);
    showToast('AI 심사원이 문서 적합성을 검토 중입니다...');

    const sysInstruction = `당신은 엄격하고 꼼꼼한 ISO 45001 선임 심사원입니다. 사용자가 작성한 문서를 평가하고, 주어진 '필수 요구사항'을 제대로 충족하는지 검토하세요. 누락된 내용, 논리적 오류, 혹은 보완해야 할 점을 3~4문장으로 명확하게 지적하고 구체적인 해결책을 제안해주세요. 말투는 정중하고 전문적인 컨설턴트 톤을 유지하세요.`;
    const prompt = `[ISO 45001 조항: ${activeDoc.id} ${activeDoc.title}]\n필수 요구사항: ${activeDoc.requirements}\n\n[작성된 문서 내용]\n${activeDoc.content}\n\n위 문서를 평가하고 피드백을 제공해주세요.`;

    try {
      const feedbackText = await generateAIText(prompt, sysInstruction);
      if (feedbackText) {
        const existingFeedback = activeDoc.feedback || '';
        const timestamp = new Date().toLocaleString('ko-KR', { month: 'short', day: 'numeric', hour: '2-digit', minute:'2-digit' });
        const newFeedback = `🤖 [AI 심사원 피드백 - ${timestamp}]\n${feedbackText}\n\n${existingFeedback}`;
        
        handleDocumentChange(activeClauseId, activeDocId, 'feedback', newFeedback);
        showToast('✨ AI 적합성 검토가 완료되어 피드백이 등록되었습니다!');
      } else {
        showToast('API Key가 없거나, AI 응답을 받아오지 못했습니다.');
      }
    } catch (error) {
      showToast('AI 검토 중 오류가 발생했습니다. (API Key 확인)');
    } finally {
      setIsAILoading(false);
    }
  };

  // ---- 렌더링 1. 로그인 화면 ----
  if (appMode === 'login') {
    return (
      <div className="flex items-center justify-center min-h-screen bg-slate-900 font-sans text-slate-800">
        <div className="bg-white p-10 rounded-2xl shadow-2xl w-full max-w-4xl grid grid-cols-1 md:grid-cols-2 overflow-hidden relative">
          <div className="pr-0 md:pr-10 border-b md:border-b-0 md:border-r border-slate-200 pb-10 md:pb-0">
            <div className="mb-8">
              <h2 className="text-2xl font-bold text-slate-900 mb-2">고객사 시스템 접속</h2>
              <p className="text-sm text-slate-500">KPMC에서 발급받은 고객사 전용 접근 코드를 입력하여 자사의 문서 시스템에 접속하세요.</p>
            </div>
            <div className="space-y-4">
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-2">고객사 접근 코드 (6자리)</label>
                <div className="relative">
                  <Key className="w-5 h-5 text-slate-400 absolute left-3 top-1/2 transform -translate-y-1/2" />
                  <input 
                    type="text" 
                    placeholder="예: 123456" 
                    value={loginCode}
                    onChange={(e) => setLoginCode(e.target.value)}
                    onKeyDown={(e) => e.key === 'Enter' && handleClientLogin()}
                    className="w-full pl-10 pr-4 py-3 bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-lg font-mono tracking-widest"
                  />
                </div>
              </div>
              <button 
                onClick={handleClientLogin}
                className="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold py-3 px-4 rounded-lg transition-colors flex items-center justify-center gap-2"
              >
                시스템 입장 <ChevronRight className="w-5 h-5" />
              </button>
            </div>
          </div>

          <div className="pl-0 md:pl-10 pt-10 md:pt-0 flex flex-col justify-center items-center bg-slate-50/50 rounded-xl">
            <div className="mb-6">
              <KpmcLogo />
            </div>
            <h2 className="text-lg font-bold text-slate-800 mb-6 text-center">컨설팅 본부 관리자 로그인</h2>
            <div className="space-y-3 w-full max-w-xs mb-6">
              <div className="relative">
                <User className="w-5 h-5 text-slate-400 absolute left-3 top-1/2 transform -translate-y-1/2" />
                <input 
                  type="text" 
                  placeholder="관리자 아이디" 
                  value={adminIdInput}
                  onChange={(e) => setAdminIdInput(e.target.value)}
                  className="w-full pl-10 pr-4 py-2.5 bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-sm"
                />
              </div>
              <div className="relative">
                <Lock className="w-5 h-5 text-slate-400 absolute left-3 top-1/2 transform -translate-y-1/2" />
                <input 
                  type="password" 
                  placeholder="비밀번호" 
                  value={adminPwInput}
                  onChange={(e) => setAdminPwInput(e.target.value)}
                  onKeyDown={(e) => e.key === 'Enter' && handleAdminLogin()}
                  className="w-full pl-10 pr-4 py-2.5 bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-sm"
                />
              </div>
            </div>
            <button 
              onClick={handleAdminLogin}
              className="w-full max-w-xs bg-white border-2 border-[#4DB6AC] text-[#4DB6AC] hover:bg-[#4DB6AC] hover:text-white font-bold py-3 px-4 rounded-lg transition-colors flex items-center justify-center gap-2 shadow-sm"
            >
              <ShieldCheck className="w-5 h-5" /> KPMC 관리자 포털 접속
            </button>
            <p className="mt-4 text-xs text-slate-400 text-center px-6">
              * 본 접속구역은 KPMC 내부 컨설턴트 및 시스템 관리자 전용입니다. 허가되지 않은 접근을 금합니다.
            </p>
          </div>
        </div>
        {toastMessage && (
          <div className="fixed bottom-8 right-8 bg-slate-800 text-white px-5 py-4 rounded-lg shadow-2xl flex items-center gap-3 animate-fade-in-up z-50">
            <CheckCircle className="w-5 h-5 text-[#4DB6AC]" />
            <span className="text-sm font-medium tracking-wide">{toastMessage}</span>
          </div>
        )}
      </div>
    );
  }

  // ---- 렌더링 2. KPMC 관리자 대시보드 ----
  if (appMode === 'admin') {
    return (
      <div className="min-h-screen bg-slate-100 font-sans text-slate-800 p-8">
        <div className="max-w-6xl mx-auto space-y-6">
          <header className="flex items-center justify-between bg-white p-6 rounded-xl shadow-sm border border-slate-200">
            <div className="flex items-center gap-4">
              <KpmcLogo />
              <div className="border-l-2 border-slate-200 pl-4">
                <h1 className="text-xl font-bold text-slate-900">ISO 45001 고객사 통합 관리 대시보드</h1>
                <p className="text-sm text-slate-500">컨설팅 대상 기업 목록 및 개별 시스템 접근</p>
              </div>
            </div>
            <div className="flex items-center gap-2">
              <button 
                onClick={() => {
                  setEditAdminId(adminConfig?.adminId || '');
                  setEditAdminPw(adminConfig?.adminPw || '');
                  setIsSettingsModalOpen(true);
                }} 
                className="flex items-center gap-2 px-4 py-2 text-sm font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors"
              >
                <Settings className="w-4 h-4" /> 계정 설정
              </button>
              <button onClick={handleLogout} className="flex items-center gap-2 px-4 py-2 text-sm font-medium text-white bg-slate-800 hover:bg-slate-900 rounded-lg transition-colors">
                <LogOut className="w-4 h-4" /> 로그아웃
              </button>
            </div>
          </header>

          <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
            {/* 신규 고객사 등록 패널 */}
            <div className="lg:col-span-1 bg-white p-6 rounded-xl shadow-sm border border-slate-200">
              <div className="flex items-center gap-2 mb-6 pb-4 border-b border-slate-100">
                <Building className="w-5 h-5 text-[#4DB6AC]" />
                <h2 className="text-lg font-bold text-slate-800">신규 고객사 등록</h2>
              </div>
              <div className="space-y-4">
                <div>
                  <label className="block text-sm font-semibold text-slate-700 mb-1">고객사(기업) 명</label>
                  <input 
                    type="text" 
                    placeholder="예: ㈜한국건설" 
                    value={newCompanyName}
                    onChange={(e) => setNewCompanyName(e.target.value)}
                    className="w-full px-4 py-2 bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-sm"
                  />
                </div>
                <button 
                  onClick={handleAddCompany}
                  className="w-full bg-[#4DB6AC] hover:bg-[#3D968E] text-white font-bold py-2.5 px-4 rounded-lg transition-colors flex items-center justify-center gap-2"
                >
                  <Plus className="w-4 h-4" /> 고객사 등록 및 코드 발급
                </button>
              </div>
              <div className="mt-6 p-4 bg-slate-50 rounded-lg border border-slate-100 text-xs text-slate-500 leading-relaxed">
                고객사를 등록하면 자동으로 **6자리 접속 코드**가 생성됩니다. 해당 코드를 고객사 담당자에게 전달하여 시스템에 접속할 수 있도록 안내해주십시오.
              </div>
            </div>

            {/* 등록된 고객사 목록 */}
            <div className="lg:col-span-2 bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
              <div className="p-6 border-b border-slate-100 flex items-center justify-between bg-slate-50/50">
                <div className="flex items-center gap-2">
                  <Users className="w-5 h-5 text-indigo-500" />
                  <h2 className="text-lg font-bold text-slate-800">등록된 고객사 목록</h2>
                </div>
                <span className="bg-indigo-100 text-indigo-700 text-xs font-bold px-2.5 py-1 rounded-full">{companies.length}개사</span>
              </div>
              
              <div className="overflow-x-auto">
                <table className="w-full text-left text-sm text-slate-600">
                  <thead className="text-xs text-slate-500 uppercase bg-slate-50 border-b border-slate-200">
                    <tr>
                      <th className="px-6 py-4">고객사명</th>
                      <th className="px-6 py-4 text-center">접속 코드 (Client Key)</th>
                      <th className="px-6 py-4">등록일자</th>
                      <th className="px-6 py-4 text-right">관리 작업</th>
                    </tr>
                  </thead>
                  <tbody>
                    {companies.length === 0 ? (
                      <tr>
                        <td colSpan="4" className="px-6 py-12 text-center text-slate-400">등록된 고객사가 없습니다. 좌측 패널에서 등록해주세요.</td>
                      </tr>
                    ) : companies.map(comp => (
                      <tr key={comp.id} className="border-b border-slate-100 hover:bg-slate-50 transition-colors">
                        <td className="px-6 py-4 font-bold text-slate-800">{comp.name}</td>
                        <td className="px-6 py-4 text-center">
                          <span className="font-mono bg-slate-200 text-slate-800 px-3 py-1.5 rounded text-lg tracking-widest">{comp.code}</span>
                        </td>
                        <td className="px-6 py-4">{comp.createdAt}</td>
                        <td className="px-6 py-4 text-right">
                          <button 
                            onClick={() => {
                              setCurrentCompany(comp);
                              setAppMode('system');
                            }}
                            className="bg-indigo-50 text-indigo-600 hover:bg-indigo-600 hover:text-white border border-indigo-200 hover:border-indigo-600 px-4 py-2 rounded-md font-semibold transition-colors"
                          >
                            시스템 접속
                          </button>
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
        
        {toastMessage && (
          <div className="fixed bottom-8 right-8 bg-slate-800 text-white px-5 py-4 rounded-lg shadow-xl flex items-center gap-3 animate-fade-in-up z-50">
            <CheckCircle className="w-5 h-5 text-emerald-400" />
            <span className="text-sm font-medium">{toastMessage}</span>
          </div>
        )}

        {/* 관리자 계정 설정 모달 */}
        {isSettingsModalOpen && (
          <div className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center z-50">
            <div className="bg-white rounded-xl shadow-2xl w-full max-w-sm overflow-hidden animate-fade-in-up">
              <div className="flex items-center justify-between px-6 py-4 border-b border-slate-200 bg-slate-50">
                <h3 className="text-lg font-bold text-slate-800 flex items-center gap-2">
                  <Settings className="w-5 h-5 text-[#4DB6AC]" />
                  관리자 계정 설정
                </h3>
                <button onClick={() => setIsSettingsModalOpen(false)} className="text-slate-400 hover:text-slate-600 transition-colors">
                  <X className="w-5 h-5" />
                </button>
              </div>
              <div className="p-6 space-y-4">
                <div>
                  <label className="block text-sm font-semibold text-slate-700 mb-1">새 관리자 아이디</label>
                  <input 
                    type="text" 
                    value={editAdminId}
                    onChange={(e) => setEditAdminId(e.target.value)}
                    className="w-full px-3 py-2 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-sm"
                  />
                </div>
                <div>
                  <label className="block text-sm font-semibold text-slate-700 mb-1">새 관리자 비밀번호</label>
                  <input 
                    type="password" 
                    value={editAdminPw}
                    onChange={(e) => setEditAdminPw(e.target.value)}
                    className="w-full px-3 py-2 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#4DB6AC] text-sm"
                  />
                </div>
              </div>
              <div className="px-6 py-4 border-t border-slate-200 bg-slate-50 flex justify-end gap-2">
                <button 
                  onClick={() => setIsSettingsModalOpen(false)}
                  className="px-4 py-2 text-sm font-medium text-slate-600 bg-white border border-slate-300 rounded-md hover:bg-slate-50 transition-colors"
                >
                  취소
                </button>
                <button 
                  onClick={handleUpdateAdminConfig}
                  className="px-4 py-2 text-sm font-medium text-white bg-[#4DB6AC] rounded-md hover:bg-[#3D968E] shadow-sm transition-colors"
                >
                  변경 저장
                </button>
              </div>
            </div>
          </div>
        )}
      </div>
    );
  }

  // ---- 렌더링 3. 개별 고객사 시스템 화면 ----
  const totalDocs = systemData.reduce((acc, clause) => acc + clause.documents.length, 0);
  const completedDocs = systemData.reduce((acc, clause) => acc + clause.documents.filter(d => d.status === 'completed' || d.status === 'approved').length, 0);
  const progressPercent = Math.round((completedDocs / totalDocs) * 100) || 0;
  const activeClause = systemData.find(c => c.id === activeClauseId);
  const activeDoc = activeClause?.documents.find(d => d.id === activeDocId);

  return (
    <div className="flex flex-col h-screen bg-slate-100 text-slate-800 font-sans">
      <header className="flex items-center justify-between px-6 py-4 bg-slate-900 border-b border-slate-800 shadow-md z-10">
        <div className="flex items-center gap-4">
          <KpmcLogo />
          <div className="ml-2 flex flex-col justify-center">
            <div className="flex items-center gap-2">
              <h1 className="text-lg font-bold text-white tracking-wide">{currentCompany?.name}</h1>
              <span className="bg-slate-700 text-slate-300 text-[10px] px-2 py-0.5 rounded font-bold uppercase tracking-wider">Workspace</span>
            </div>
            <p className="text-xs text-[#4DB6AC] font-medium tracking-wider mt-0.5">ISO 45001 시스템 스튜디오</p>
          </div>
        </div>
        <div className="flex items-center gap-5">
          {isAdmin && (
            <button 
              onClick={() => setAppMode('admin')}
              className="flex items-center gap-2 px-3 py-1.5 text-xs font-bold text-indigo-300 bg-indigo-900/50 hover:bg-indigo-800 border border-indigo-700 rounded transition-colors mr-2"
            >
              <ArrowLeft className="w-3 h-3" /> 관리자 목록으로
            </button>
          )}

          <div className="flex items-center gap-3 text-sm font-medium hidden md:flex">
            <span className="text-slate-300">전체 진행률</span>
            <div className="w-32 bg-slate-700 rounded-full h-2.5 shadow-inner">
              <div className="bg-[#4DB6AC] h-2.5 rounded-full transition-all duration-500" style={{ width: `${progressPercent}%` }}></div>
            </div>
            <span className="text-[#4DB6AC] w-10 text-right">{progressPercent}%</span>
          </div>
          
          <div className="flex items-center border-l border-slate-700 pl-5 gap-2">
            <button 
              onClick={() => setViewMode(viewMode === 'editor' ? 'dashboard' : 'editor')}
              className="flex items-center gap-2 px-3 py-2 text-sm font-medium text-slate-200 bg-slate-800 hover:bg-slate-700 rounded-md transition-colors border border-slate-600"
            >
              <BarChart className="w-4 h-4 text-[#4DB6AC]" />
              {viewMode === 'editor' ? '대시보드 보기' : '에디터 보기'}
            </button>
            
            <button 
              onClick={saveToServer}
              disabled={isSyncing || isAILoading}
              className={`flex items-center gap-2 px-4 py-2 text-sm font-medium text-white rounded-md transition-colors shadow-sm ${isSyncing || isAILoading ? 'bg-indigo-400 cursor-not-allowed' : 'bg-indigo-600 hover:bg-indigo-500'}`}
            >
              <Save className={`w-4 h-4 ${isSyncing ? 'animate-spin' : ''}`} />
              {isSyncing ? '동기화 중...' : '서버에 저장'}
            </button>

            <div className="relative group hidden sm:block">
              <button className="flex items-center gap-2 px-3 py-2 text-sm font-medium text-slate-200 bg-slate-800 border border-slate-600 hover:bg-slate-700 rounded-md transition-colors">
                <Download className="w-4 h-4 text-slate-400" />
                내보내기
              </button>
              <div className="absolute right-0 mt-2 w-48 bg-white border border-slate-200 rounded-md shadow-xl hidden group-hover:block z-50 overflow-hidden">
                <button onClick={exportDataReport} className="w-full text-left px-4 py-3 text-sm text-slate-700 hover:bg-slate-50 flex items-center gap-2 transition-colors">
                  <FileDown className="w-4 h-4 text-indigo-600"/> 마크다운/텍스트 리포트
                </button>
                <button onClick={exportDataJson} className="w-full text-left px-4 py-3 text-sm text-slate-700 hover:bg-slate-50 flex items-center gap-2 border-t border-slate-100 transition-colors">
                  <Download className="w-4 h-4 text-emerald-600"/> JSON 백업 데이터
                </button>
              </div>
            </div>

            <button onClick={handleLogout} title="로그아웃" className="ml-2 p-2 text-slate-400 hover:text-white hover:bg-slate-800 rounded-md transition-colors">
              <LogOut className="w-5 h-5" />
            </button>
          </div>
        </div>
      </header>

      <div className="flex flex-1 overflow-hidden">
        <aside className="w-72 bg-slate-800 border-r border-slate-700 flex flex-col overflow-y-auto shadow-inner">
          <div className="p-5 text-xs font-bold text-slate-400 uppercase tracking-widest border-b border-slate-700 bg-slate-800/50 sticky top-0 z-10 space-y-3">
            <span>요구사항 목차</span>
            <div className="relative">
              <Search className="w-4 h-4 text-slate-500 absolute left-3 top-1/2 transform -translate-y-1/2" />
              <input 
                type="text" 
                placeholder="문서 번호, 제목, 내용 검색..." 
                value={searchQuery}
                onChange={(e) => setSearchQuery(e.target.value)}
                className="w-full bg-slate-900 border border-slate-600 text-slate-200 text-xs rounded-md pl-9 pr-3 py-2 focus:outline-none focus:border-[#4DB6AC] transition-colors"
              />
            </div>
          </div>
          <nav className="flex-1 px-3 py-4 space-y-2">
            {filteredData.length === 0 ? (
              <div className="text-center text-slate-500 text-sm py-4">검색 결과가 없습니다.</div>
            ) : filteredData.map((clause) => {
              const isActive = activeClauseId === clause.id;
              const completedInClause = clause.documents.filter(d => d.status === 'completed' || d.status === 'approved').length;
              
              return (
                <div key={clause.id} className="mb-2">
                  <button
                    onClick={() => {
                      setActiveClauseId(clause.id);
                      if (clause.documents.length > 0) setActiveDocId(clause.documents[0].id);
                      setViewMode('editor');
                    }}
                    className={`w-full flex items-center justify-between px-3 py-2.5 rounded-md text-sm font-medium transition-all ${
                      isActive ? 'bg-indigo-600 text-white shadow-md' : 'text-slate-300 hover:bg-slate-700 hover:text-white'
                    }`}
                  >
                    <div className="flex items-center gap-2.5">
                      <FolderOpen className={`w-4 h-4 ${isActive ? 'text-indigo-200' : 'text-slate-400'}`} />
                      <span className="truncate">{clause.title}</span>
                    </div>
                    <span className={`text-xs px-2 py-0.5 rounded-full ${isActive ? 'bg-indigo-500/50' : 'bg-slate-700 text-slate-400'}`}>
                      {completedInClause}/{clause.documents.length}
                    </span>
                  </button>
                  
                  {isActive && viewMode === 'editor' && (
                    <div className="ml-5 mt-2 space-y-1 pl-3 border-l-2 border-slate-600">
                      {clause.documents.map(doc => (
                        <button
                          key={doc.id}
                          onClick={() => setActiveDocId(doc.id)}
                          className={`w-full flex items-center gap-2.5 px-3 py-2 rounded-md text-sm transition-all ${
                            activeDocId === doc.id ? 'bg-slate-700 text-white font-medium shadow-sm' : 'text-slate-400 hover:bg-slate-700/50 hover:text-slate-200'
                          }`}
                        >
                          {getStatusIcon(doc.status)}
                          <span className="truncate text-left flex-1">{doc.title}</span>
                        </button>
                      ))}
                      <button 
                        onClick={() => { setTargetClauseId(clause.id); setIsAddModalOpen(true); }}
                        className="w-full flex items-center justify-center gap-2 px-3 py-2 mt-2 rounded-md text-xs font-semibold border border-dashed border-slate-600 text-slate-400 hover:text-indigo-300 hover:border-indigo-400 hover:bg-slate-800 transition-all"
                      >
                        <Plus className="w-3 h-3" />
                        자사 규정/문서 추가
                      </button>
                    </div>
                  )}
                </div>
              );
            })}
          </nav>
        </aside>

        {viewMode === 'editor' && activeDoc && (
          <main className="flex-1 flex flex-col bg-slate-100 p-8 overflow-y-auto">
            <div className="max-w-5xl w-full mx-auto space-y-6">
              
              <div className="bg-white rounded-lg p-7 shadow-sm border-t-4 border-indigo-600">
                <div className="flex items-start justify-between mb-5">
                  <div>
                    <div className="flex items-center gap-3 text-sm text-indigo-600 font-semibold mb-2">
                      <span className="bg-indigo-50 px-2 py-1 rounded border border-indigo-100 text-indigo-700">문서번호: {activeDoc.id}</span>
                      <ChevronRight className="w-4 h-4 text-slate-400" />
                      <span className="text-slate-600">{activeClause.title}</span>
                      <div className="flex items-center gap-1 ml-2 px-2 py-1 bg-slate-100 rounded text-slate-500 text-xs font-medium border border-slate-200">
                        <History className="w-3 h-3" />
                        <span>Ver {activeDoc.version || '1.0'}</span>
                        <span className="ml-1 border-l border-slate-300 pl-2">개정일: {activeDoc.lastModified || getCurrentDate()}</span>
                      </div>
                    </div>
                    <h2 className="text-3xl font-bold text-slate-900 tracking-tight">{activeDoc.title}</h2>
                  </div>
                  
                  <div className="flex flex-col items-end gap-2">
                    <span className="text-xs font-bold text-slate-400 uppercase tracking-wider">문서 승인 상태 (ISO 7.5.2)</span>
                    <select
                      value={activeDoc.status}
                      onChange={(e) => {
                        handleDocumentChange(activeClauseId, activeDocId, 'status', e.target.value);
                        handleDocumentChange(activeClauseId, activeDocId, 'lastModified', getCurrentDate());
                      }}
                      className={`text-sm rounded-md border-0 py-2 pl-4 pr-10 font-bold shadow-sm ring-1 ring-inset focus:ring-2 focus:ring-inset sm:text-sm sm:leading-6 transition-colors ${
                        activeDoc.status === 'completed' || activeDoc.status === 'approved' ? 'bg-emerald-50 text-emerald-700 ring-emerald-200 focus:ring-emerald-600' :
                        activeDoc.status === 'in_progress' || activeDoc.status === 'review' ? 'bg-amber-50 text-amber-700 ring-amber-200 focus:ring-amber-600' :
                        'bg-slate-50 text-slate-700 ring-slate-200 focus:ring-indigo-600'
                      }`}
                    >
                      <option value="not_started">초안 작성/대기</option>
                      <option value="review">검토 중 (Under Review)</option>
                      <option value="approved">승인 및 배포 완료</option>
                    </select>
                  </div>
                </div>
                
                <div className="flex flex-col gap-4">
                  <div className="bg-slate-50 rounded-lg p-5 border border-slate-200 flex flex-col gap-4">
                    <div className="flex justify-between items-start gap-4">
                      <div>
                        <h3 className="text-sm font-bold text-slate-700 flex items-center gap-2 mb-2">
                          <FileText className="w-4 h-4 text-[#4DB6AC]" /> ISO 45001 요구사항 및 컴플라이언 가이드
                        </h3>
                        <p className="text-sm text-slate-600 leading-relaxed">{activeDoc.requirements}</p>
                      </div>
                    </div>
                    
                    <div className="flex flex-wrap items-center gap-2 pt-4 border-t border-slate-200">
                      <button 
                        onClick={handleLoadExample}
                        disabled={isAILoading}
                        className="flex items-center gap-2 bg-white hover:bg-[#4DB6AC]/10 text-[#308A82] border border-[#4DB6AC]/40 px-3 py-2 rounded-md transition-colors text-xs font-bold shadow-sm disabled:opacity-50"
                      >
                        <Lightbulb className="w-4 h-4" /> KPMC 예시 템플릿 적용
                      </button>
                      
                      <button 
                        onClick={() => handleAIDraftGeneration(activeDoc)}
                        disabled={isAILoading || activeDoc.status === 'approved'}
                        className="flex items-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 px-3 py-2 rounded-md transition-colors text-xs font-bold shadow-sm disabled:opacity-50"
                      >
                        {isAILoading ? <Loader2 className="w-4 h-4 animate-spin" /> : <Sparkles className="w-4 h-4" />}
                        ✨ AI 초안 작성
                      </button>
                      
                      <button 
                        onClick={() => handleAIComplianceCheck(activeDoc)}
                        disabled={isAILoading || !activeDoc.content || activeDoc.status === 'approved'}
                        className="flex items-center gap-2 bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 px-3 py-2 rounded-md transition-colors text-xs font-bold shadow-sm disabled:opacity-50"
                      >
                        {isAILoading ? <Loader2 className="w-4 h-4 animate-spin" /> : <Wand2 className="w-4 h-4" />}
                        ✨ AI 적합성 심사 (리뷰)
                      </button>
                    </div>
                  </div>

                  {(activeDoc.status !== 'approved' && activeDoc.status !== 'completed') ? (
                    <div className="bg-indigo-50 rounded-lg p-5 border border-indigo-100 shadow-inner">
                      <h3 className="text-sm font-bold text-indigo-800 flex items-center gap-2 mb-2">
                        <MessageSquare className="w-4 h-4 text-indigo-600" /> KPMC 컨설턴트 및 AI 심사원 피드백
                      </h3>
                      <textarea
                        value={activeDoc.feedback || ''}
                        onChange={(e) => handleDocumentChange(activeClauseId, activeDocId, 'feedback', e.target.value)}
                        readOnly={!isAdmin} 
                        placeholder={isAdmin ? "컨설턴트가 문서 보완점이나 피드백을 남기는 공간입니다." : "KPMC 담당 컨설턴트 또는 AI 심사원의 피드백이 등록되는 공간입니다."}
                        className={`w-full bg-white/60 border border-indigo-200 rounded-md p-3 text-sm text-indigo-900 placeholder-indigo-300 focus:outline-none focus:ring-2 focus:ring-indigo-400 resize-none h-32 ${!isAdmin && 'cursor-not-allowed bg-slate-100/50'}`}
                      />
                    </div>
                  ) : (
                    <div className="bg-emerald-50 rounded-lg p-4 border border-emerald-200 flex items-center gap-3">
                      <CheckCircle className="w-5 h-5 text-emerald-600" />
                      <div>
                        <p className="text-sm font-bold text-emerald-800">승인 및 공식 문서화 완료</p>
                        <p className="text-xs text-emerald-600 mt-0.5">이 문서는 최종 승인되었습니다. 피드백이 종료되었으며, 필요 시 아래 에디터에서 내용을 계속 수정 및 개정할 수 있습니다.</p>
                      </div>
                    </div>
                  )}
                </div>
              </div>

              <div className="bg-white shadow-md border border-slate-200 flex flex-col flex-1 min-h-[700px] mx-auto w-full max-w-[210mm]">
                <div className="border-b border-slate-200 px-8 py-3 flex items-center justify-between bg-slate-50">
                  <span className="text-sm font-bold text-slate-500 tracking-widest uppercase">공식 문서 에디터</span>
                  <div className="flex items-center gap-1">
                    <button onClick={() => insertMarkdown('**', '**')} className="p-1.5 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded transition-colors" title="굵게"><Bold className="w-4 h-4" /></button>
                    <button onClick={() => insertMarkdown('*', '*')} className="p-1.5 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded transition-colors" title="기울임"><Italic className="w-4 h-4" /></button>
                    <div className="w-px h-4 bg-slate-300 mx-1"></div>
                    <button onClick={() => insertMarkdown('### ', '')} className="p-1.5 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded transition-colors" title="제목"><Heading className="w-4 h-4" /></button>
                    <button onClick={() => insertMarkdown('- ', '')} className="p-1.5 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded transition-colors" title="목록"><ListIcon className="w-4 h-4" /></button>
                  </div>
                </div>
                <textarea
                  id="document-editor"
                  value={activeDoc.content}
                  onChange={(e) => {
                    handleDocumentChange(activeClauseId, activeDocId, 'content', e.target.value);
                    if (!activeDoc.version) handleDocumentChange(activeClauseId, activeDocId, 'version', '1.0');
                    if (!activeDoc.lastModified) handleDocumentChange(activeClauseId, activeDocId, 'lastModified', getCurrentDate());
                  }}
                  placeholder="이곳에 공식 절차, 지침 또는 매뉴얼의 내용을 작성하십시오. (Markdown 형식 지원)&#13;&#10;&#13;&#10;예시:&#13;&#10;1. 목적&#13;&#10;2. 적용범위&#13;&#10;3. 책임과 권한&#13;&#10;4. 업무절차&#13;&#10;&#13;&#10;또는 위 메뉴에서 [✨ AI 초안 작성] 버튼을 클릭해보세요!"
                  className="flex-1 w-full p-12 bg-white resize-none outline-none focus:ring-0 font-sans text-base leading-loose text-slate-800 placeholder-slate-300"
                />
              </div>
            </div>
          </main>
        )}

        {viewMode === 'dashboard' && (
          <main className="flex-1 flex flex-col bg-slate-100 p-8 overflow-y-auto">
            <div className="max-w-6xl mx-auto w-full space-y-8">
              <div className="bg-white p-8 rounded-lg shadow-sm border-l-4 border-indigo-600">
                <h2 className="text-2xl font-bold text-slate-900 mb-2 tracking-tight">[{currentCompany?.name}] 문서화 진행 현황 대시보드</h2>
                <p className="text-slate-600">ISO 45001 규격에 따른 안전보건경영시스템 구축 상태를 종합적으로 모니터링합니다.</p>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div className="bg-white p-6 rounded-lg border border-slate-200 shadow-sm flex items-center gap-5">
                  <div className="bg-slate-100 p-4 rounded-full"><FileText className="w-7 h-7 text-slate-700" /></div>
                  <div>
                    <p className="text-sm text-slate-500 font-bold uppercase tracking-wider mb-1">총 요구 문서</p>
                    <p className="text-3xl font-black text-slate-900">{totalDocs}<span className="text-lg text-slate-400 font-medium ml-1">건</span></p>
                  </div>
                </div>
                <div className="bg-white p-6 rounded-lg border border-slate-200 shadow-sm flex items-center gap-5">
                  <div className="bg-emerald-50 p-4 rounded-full"><CheckCircle className="w-7 h-7 text-emerald-600" /></div>
                  <div>
                    <p className="text-sm text-slate-500 font-bold uppercase tracking-wider mb-1">승인/완료</p>
                    <p className="text-3xl font-black text-slate-900">{completedDocs}<span className="text-lg text-slate-400 font-medium ml-1">건</span></p>
                  </div>
                </div>
                <div className="bg-white p-6 rounded-lg border border-slate-200 shadow-sm flex items-center gap-5">
                  <div className="bg-amber-50 p-4 rounded-full"><Clock className="w-7 h-7 text-amber-600" /></div>
                  <div>
                    <p className="text-sm text-slate-500 font-bold uppercase tracking-wider mb-1">진행/대기 중</p>
                    <p className="text-3xl font-black text-slate-900">{totalDocs - completedDocs}<span className="text-lg text-slate-400 font-medium ml-1">건</span></p>
                  </div>
                </div>
              </div>

              <div className="bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
                <div className="px-8 py-5 border-b border-slate-200 bg-slate-50 flex justify-between items-center">
                  <h3 className="font-bold text-slate-800 text-lg">조항별 이행 상태 상세</h3>
                </div>
                <div className="divide-y divide-slate-100">
                  {systemData.map(clause => {
                    const clauseTotal = clause.documents.length;
                    const clauseCompleted = clause.documents.filter(d => d.status === 'completed' || d.status === 'approved').length;
                    const clausePercent = Math.round((clauseCompleted / clauseTotal) * 100) || 0;

                    return (
                      <div key={clause.id} className="p-8 hover:bg-slate-50 transition-colors">
                        <div className="flex justify-between items-end mb-4">
                          <h4 className="font-bold text-slate-900 text-lg">{clause.title}</h4>
                          <div className="flex items-center gap-3">
                            <span className="text-sm font-bold text-slate-500">{clauseCompleted} / {clauseTotal} 완료</span>
                            <span className={`text-sm font-bold px-3 py-1 rounded-full ${
                              clausePercent === 100 ? 'bg-emerald-100 text-emerald-700' : 
                              clausePercent > 0 ? 'bg-indigo-100 text-indigo-700' : 'bg-slate-100 text-slate-600'
                            }`}>{clausePercent}%</span>
                          </div>
                        </div>
                        <div className="w-full bg-slate-200 rounded-full h-2 mb-6 shadow-inner">
                          <div className={`h-2 rounded-full transition-all duration-500 ${clausePercent === 100 ? 'bg-emerald-500' : 'bg-indigo-500'}`} style={{ width: `${clausePercent}%` }}></div>
                        </div>
                        
                        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                          {clause.documents.map(doc => (
                            <div key={doc.id} className="flex items-start gap-3 p-4 rounded-lg border border-slate-200 bg-white shadow-sm hover:shadow-md transition-shadow cursor-pointer" onClick={() => { setActiveClauseId(clause.id); setActiveDocId(doc.id); setViewMode('editor'); }}>
                              <div className="mt-0.5">{getStatusIcon(doc.status)}</div>
                              <div className="flex-1 min-w-0">
                                <p className="text-sm font-bold text-slate-800 mb-1 leading-tight">{doc.id} {doc.title}</p>
                                <p className={`text-xs font-semibold ${
                                  doc.status === 'completed' || doc.status === 'approved' ? 'text-emerald-600' :
                                  doc.status === 'in_progress' || doc.status === 'review' ? 'text-amber-600' : 'text-slate-400'
                                }`}>{getStatusText(doc.status)}</p>
                              </div>
                            </div>
                          ))}
                        </div>
                      </div>
                    )
                  })}
                </div>
              </div>
            </div>
          </main>
        )}
      </div>

      {toastMessage && (
        <div className="fixed bottom-8 right-8 bg-slate-900 text-white px-5 py-4 rounded-lg shadow-2xl flex items-center gap-3 animate-fade-in-up z-50 border border-slate-700">
          <CheckCircle className="w-5 h-5 text-emerald-400" />
          <span className="text-sm font-medium tracking-wide">{toastMessage}</span>
        </div>
      )}

      {isAddModalOpen && (
        <div className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center z-50">
          <div className="bg-white rounded-xl shadow-2xl w-full max-w-md overflow-hidden animate-fade-in-up">
            <div className="flex items-center justify-between px-6 py-4 border-b border-slate-200 bg-slate-50">
              <h3 className="text-lg font-bold text-slate-800 flex items-center gap-2">
                <Plus className="w-5 h-5 text-indigo-600" />
                자사 규정/문서 추가
              </h3>
              <button onClick={() => setIsAddModalOpen(false)} className="text-slate-400 hover:text-slate-600 transition-colors">
                <X className="w-5 h-5" />
              </button>
            </div>
            <div className="p-6 space-y-4">
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-1">문서 번호 / 식별자 <span className="text-red-500">*</span></label>
                <input 
                  type="text" 
                  placeholder="예: 4.4, 지침-01, 절차-안전-01" 
                  value={newDoc.id}
                  onChange={(e) => setNewDoc({...newDoc, id: e.target.value})}
                  className="w-full px-3 py-2 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm"
                />
              </div>
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-1">문서 제목 <span className="text-red-500">*</span></label>
                <input 
                  type="text" 
                  placeholder="예: 도급업체 안전관리 절차서" 
                  value={newDoc.title}
                  onChange={(e) => setNewDoc({...newDoc, title: e.target.value})}
                  className="w-full px-3 py-2 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm"
                />
              </div>
              <div>
                <label className="block text-sm font-semibold text-slate-700 mb-1">요구사항 / 작성 목적</label>
                <textarea 
                  placeholder="이 문서가 작성되어야 하는 목적이나 포함되어야 할 핵심 내용을 메모하세요." 
                  value={newDoc.requirements}
                  onChange={(e) => setNewDoc({...newDoc, requirements: e.target.value})}
                  className="w-full px-3 py-2 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm h-24 resize-none"
                />
              </div>
            </div>
            <div className="px-6 py-4 border-t border-slate-200 bg-slate-50 flex justify-end gap-2">
              <button 
                onClick={() => setIsAddModalOpen(false)}
                className="px-4 py-2 text-sm font-medium text-slate-600 bg-white border border-slate-300 rounded-md hover:bg-slate-50 transition-colors"
              >
                취소
              </button>
              <button 
                onClick={handleAddDocument}
                className="px-4 py-2 text-sm font-medium text-white bg-indigo-600 rounded-md hover:bg-indigo-700 shadow-sm transition-colors"
              >
                문서 추가하기
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}````````