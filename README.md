# fenbid-hsu
SPDX-License-Identifier
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title BaseChain 신규 토큰 컨트랙트
 * @dev Base 체인에 배포하기 위한 완전 새로운 ERC20 토큰입니다.
 *      기존 템플릿을 사용하지 않고 새로 작성된 코드입니다.
 * @author Grok (xAI)
 */
contract HaliRelinToken {
    
    // ==================== 상태 변수 ====================
    string public name;           // 토큰 이름
    string public symbol;         // 토큰 심볼
    uint8 public decimals;        // 소수점 자리수
    uint256 public totalSupply;   // 총 공급량
    
    // 소유자 주소 (Owner)
    address public owner;
    
    // 잔액 매핑
    mapping(address => uint256) private _balances;
    
    // 허용(Approve) 매핑
    mapping(address => mapping(address => uint256)) private _allowances;
    
    // ==================== 이벤트 ====================
    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
    event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);
    
    /**
     * @dev 컨트랙트 생성자 - 배포 시 초기 설정
     */
    constructor() {
        name = "Hali Relin Token";
        symbol = "HRL";
        decimals = 18;
        owner = msg.sender;
        
        // 초기 공급량: 1,000,000 토큰 (18 decimals)
        uint256 initialSupply = 1000000 * (10 ** uint256(decimals));
        _balances[msg.sender] = initialSupply;
        totalSupply = initialSupply;
        
        emit Transfer(address(0), msg.sender, initialSupply);
    }
    
    /**
     * @dev 잔액 조회 함수
     * @param account 조회할 주소
     */
    function balanceOf(address account) public view returns (uint256) {
        return _balances[account];
    }
    
    /**
     * @dev 토큰 전송 함수
     * @param to 받는 주소
     * @param amount 전송할 양
     */
    function transfer(address to, uint256 amount) public returns (bool) {
        _transfer(msg.sender, to, amount);
        return true;
    }
    
    /**
     * @dev 내부 전송 로직
     */
    function _transfer(address from, address to, uint256 amount) internal {
        require(from != address(0), "전송 주소는 zero address일 수 없습니다");
        require(to != address(0), "받는 주소는 zero address일 수 없습니다");
        require(_balances[from] >= amount, "잔액이 부족합니다");
        
        _balances[from] -= amount;
        _balances[to] += amount;
        
        emit Transfer(from, to, amount);
    }
    
    /**
     * @dev approve 함수 - spender에게 일정량 사용 허용
     */
    function approve(address spender, uint256 amount) public returns (bool) {
        require(spender != address(0), "spender는 zero address일 수 없습니다");
        
        _allowances[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }
    
    /**
     * @dev allowance 조회
     */
    function allowance(address tokenOwner, address spender) public view returns (uint256) {
        return _allowances[tokenOwner][spender];
    }
    
    /**
     * @dev transferFrom 함수
     */
    function transferFrom(address from, address to, uint256 amount) public returns (bool) {
        uint256 currentAllowance = _allowances[from][msg.sender];
        require(currentAllowance >= amount, "허용된 금액을 초과했습니다");
        
        _transfer(from, to, amount);
        _allowances[from][msg.sender] = currentAllowance - amount;
        
        return true;
    }
    
    /**
     * @dev 민팅 함수 (Owner 전용)
     * @param to 민팅 받을 주소
     * @param amount 민팅할 양
     */
    function mint(address to, uint256 amount) public {
        require(msg.sender == owner, "Owner만 민팅할 수 있습니다");
        require(to != address(0), "zero address로 민팅할 수 없습니다");
        
        _balances[to] += amount;
        totalSupply += amount;
        
        emit Transfer(address(0), to, amount);
    }
    
    /**
     * @dev 소유권 이전 함수
     * @param newOwner 새로운 Owner 주소
     */
    function transferOwnership(address newOwner) public {
        require(msg.sender == owner, "Owner만 소유권을 이전할 수 있습니다");
        require(newOwner != address(0), "new owner는 zero address일 수 없습니다");
        
        address oldOwner = owner;
        owner = newOwner;
        
        emit OwnershipTransferred(oldOwner, newOwner);
    }
    
    /**
     * @dev renounceOwnership - 소유권 포기
     */
    function renounceOwnership() public {
        require(msg.sender == owner, "Owner만 포기할 수 있습니다");
        owner = address(0);
        emit OwnershipTransferred(msg.sender, address(0));
    }
}
