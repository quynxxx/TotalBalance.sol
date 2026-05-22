# TotalBalance.sol
TotalBalance.sol
pragma solidity ^0.8.20;
contract TotalBalance {
    function get() public view returns(uint) {
        return address(this).balance;
    }
}
