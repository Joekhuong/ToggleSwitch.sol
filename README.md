# ToggleSwitch.sol
Remix - Deploy Contract On Base Network ToggleSwitch.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ToggleSwitch {
    bool public status;

    function toggle() public {
        status = !status;
    }
}
